Below is a ready-to-post English write-up for Reddit, GitHub, Hackaday, forums, etc. I wrote it as a technical reverse-engineering note rather than a casual comment.

---
<img width="586" height="396" alt="image" src="https://github.com/user-attachments/assets/eee563ab-9c16-4612-9e77-b5556a6a89f2" />


# Reverse Engineering and Driving the FOC65LiPo / DDSM-Compatible Hub Motor with Arduino and ESP32

I recently bought a small integrated FOC hub motor sold on Taobao under markings such as **FOC65LiPo**. The listing described it as a “485 bus” motor, which initially led me down the wrong path.

After testing, checking other buyers' reverse-engineering notes, and finally getting the motor running with both an Arduino Uno and an ESP32, the motor appears to use a **DDSM400 / DDSM210-style single-wire half-duplex serial protocol**, not normal two-wire RS485.

This post documents everything I found so others do not have to repeat the same reverse-engineering process.

## Motor identification

The motor is a compact direct-drive hub motor with an integrated FOC controller and magnetic encoder. Similar motors are used in powered wheels for floor-cleaning robots and appliances.

The unit I tested has four wires:

```text
Red     Motor power +
Black   Motor power - / GND
White   Single-wire communication bus
Yellow  Unused / Reserved
```

The yellow and white wires are **not RS485 A/B**.

I initially connected them to a USB-RS485 adapter and tried both A/B polarities. TX activity was visible, but the motor never responded. Multiple baud rates and even Modbus RTU probing also produced no response.

The breakthrough came from other owners who had successfully reverse engineered the same motor. Their notes showed that the white wire is a **single-wire serial bus**, very similar to the DDSM400 family.

## Confirmed communication format

The working communication parameters are:

```text
Baud rate:       38400
Data bits:       8
Parity:          None
Stop bits:       1
Bus:             Single-wire half-duplex
Logic:           Inverted UART-like signaling
Frame length:    10 bytes
Checksum:        CRC-8/MAXIM
Speed unit:      0.1 RPM
```

The electrical behavior is unusual compared with normal UART.

The bus sits LOW when idle.

Conceptually:

```text
Normal UART:
Idle HIGH
Start LOW
Data
Stop HIGH

This motor:
Idle LOW
Start HIGH
Inverted data
Stop LOW
```

For the implementation that worked for me:

```text
Logical 0 -> actively drive the GPIO HIGH
Logical 1 -> release the GPIO as INPUT / high impedance
```

That means the same GPIO is used for both transmit and receive.

## Wiring

### Arduino Uno

```text
Motor red    -> External battery +
Motor black  -> External battery -
Motor black  -> Arduino GND
Motor white  -> Arduino D2
Motor yellow -> Not connected
```

This worked directly with the Uno's GPIO.

### ESP32 LOLIN D32

The ESP32 also worked directly at 3.3 V logic level.

The working wiring was:

```text
Motor red    -> External battery +
Motor black  -> External battery -
Motor black  -> ESP32 GND
Motor white  -> ESP32 GPIO25
Motor yellow -> Not connected
```

I first tried GPIO18 on my LOLIN D32 and the motor did not respond.

Changing only the bus pin to **GPIO25** made it work.

So for this particular board, GPIO25 is the pin I recommend using.

The motor is powered directly from the external battery. Do not power the motor from the Arduino or ESP32.

## Protocol structure

Each command is 10 bytes.

A simplified frame looks like:

```text
Byte 0    Motor ID
Byte 1    Command
Byte 2-8  Data
Byte 9    CRC-8/MAXIM
```

The default motor ID may be `1` or `2`.

I successfully used ID 1.

## Known working frames

For motor ID 1:

### Enable motor

```text
01 A0 08 00 00 00 00 00 00 6F
```

### Set speed-control mode

```text
01 A0 02 00 00 00 00 00 00 E4
```

### Stop / 0 RPM

```text
01 64 00 00 00 00 00 00 00 50
```

### +30 RPM

Speed is encoded in units of 0.1 RPM.

30 RPM = 300 = `0x012C`

```text
01 64 01 2C 00 00 00 00 00 A6
```

Negative RPM values use a signed 16-bit representation.

## CRC-8/MAXIM

This is the CRC function I used:

```cpp
uint8_t crc8Maxim(const uint8_t *data, uint8_t len)
{
    uint8_t crc = 0;

    for (uint8_t i = 0; i < len; i++)
    {
        crc ^= data[i];

        for (uint8_t j = 0; j < 8; j++)
        {
            if (crc & 0x01)
                crc = (crc >> 1) ^ 0x8C;
            else
                crc >>= 1;
        }
    }

    return crc;
}
```

The CRC is calculated over bytes 0 through 8 and stored in byte 9.

## Why `Serial.write()` does not work directly

A normal UART provides separate TX and RX lines.

This motor instead uses:

```text
One wire
   |
   +-- transmit
   |
   +-- receive
```

It is also logically inverted.

Because of that, using:

```cpp
Serial1.write(frame, 10);
```

is not enough unless you add suitable external hardware to convert a conventional UART into this single-wire inverted bus.

Instead, I implemented the UART timing manually using GPIO bit-banging.

At 38400 baud:

```text
1 / 38400 = 26.04 us per bit
```

So each bit is held for about 26 microseconds.

## Minimal transmit routine

The core concept is very small:

```cpp
void sendByte(uint8_t b)
{
    // Start bit
    busHigh();
    delayMicroseconds(26);

    // 8 data bits, LSB first
    for (int i = 0; i < 8; i++)
    {
        if (b & 1)
            busRelease();
        else
            busHigh();

        delayMicroseconds(26);
        b >>= 1;
    }

    // Stop bit
    busRelease();
    delayMicroseconds(26);
}
```

Where:

```cpp
busHigh();
```

actively drives the GPIO HIGH, and:

```cpp
busRelease();
```

changes the GPIO to INPUT / high impedance.

## Arduino Uno implementation

For the Uno I used D2.

The low-level bus functions were:

```cpp
#define BUS_BIT PD2

inline void busHigh()
{
    PORTD |= _BV(BUS_BIT);
    DDRD  |= _BV(BUS_BIT);
}

inline void busRelease()
{
    DDRD  &= ~_BV(BUS_BIT);
    PORTD &= ~_BV(BUS_BIT);
}
```

Then a complete 10-byte frame is transmitted with:

```cpp
void sendFrame(const uint8_t *frame)
{
    busRelease();
    delayMicroseconds(52);

    noInterrupts();

    for (uint8_t i = 0; i < 10; i++)
        sendByte(frame[i]);

    interrupts();

    busRelease();
}
```

Disabling interrupts while sending the complete frame makes the timing much more consistent.

## ESP32 implementation

The ESP32 version needed slightly more care because task scheduling and interrupts can disturb software-generated UART timing.

I used direct GPIO output-enable register control on a LOLIN D32.

The working pin was:

```cpp
#define BUS_PIN 25
#define BUS_MASK (1UL << BUS_PIN)
```

The bus functions:

```cpp
inline void busHigh()
{
    REG_WRITE(GPIO_ENABLE_W1TS_REG, BUS_MASK);
}

inline void busRelease()
{
    REG_WRITE(GPIO_ENABLE_W1TC_REG, BUS_MASK);
}
```

During setup, the GPIO output latch is set HIGH once:

```cpp
REG_WRITE(GPIO_OUT_W1TS_REG, BUS_MASK);
busRelease();
```

Then the whole 10-byte frame is transmitted with interrupts disabled:

```cpp
void sendFrame(const uint8_t *frame)
{
    busRelease();
    delayMicroseconds(52);

    noInterrupts();

    for (uint8_t i = 0; i < 10; i++)
        sendByte(frame[i]);

    interrupts();

    busRelease();
}
```

This worked with the ESP32's native 3.3 V GPIO.

## Building a speed command

This is the function I used:

```cpp
void buildSpeedFrame(uint8_t id, float rpm, uint8_t *frame)
{
    int16_t speedValue = (int16_t)(rpm * 10.0f);

    frame[0] = id;
    frame[1] = 0x64;

    frame[2] = (speedValue >> 8) & 0xFF;
    frame[3] = speedValue & 0xFF;

    for (int i = 4; i <= 8; i++)
        frame[i] = 0;

    frame[9] = crc8Maxim(frame, 9);
}
```

Example:

```cpp
uint8_t frame[10];

buildSpeedFrame(1, 30.0f, frame);
sendFrame(frame);
```

## Enabling the motor

The motor does not simply start accepting speed commands after power-up.

I used this sequence:

```text
Power on
    |
    v
Enable
    |
    v
Speed Mode
    |
    v
Repeated Speed Commands
```

The frame builder for mode commands:

```cpp
void buildModeFrame(uint8_t id, uint8_t mode, uint8_t *frame)
{
    frame[0] = id;
    frame[1] = 0xA0;
    frame[2] = mode;

    for (int i = 3; i <= 8; i++)
        frame[i] = 0;

    frame[9] = crc8Maxim(frame, 9);
}
```

Enable:

```cpp
buildModeFrame(1, 0x08, frame);
sendFrame(frame);
```

Speed mode:

```cpp
buildModeFrame(1, 0x02, frame);
sendFrame(frame);
```

## Important: keep sending the speed command

One thing that confused me during initial testing was that the motor would move only slightly and then stop.

The reason was that I initially transmitted the RPM command only once.

The motor expects a continuing command stream.

This worked reliably:

```cpp
uint32_t start = millis();

while (millis() - start < 3000)
{
    sendFrame(speedFrame);
    delay(20);
}
```

So I currently send the speed frame roughly every 20 ms, approximately 50 Hz.

The actual frame transmission itself takes around 2.6 ms at 38400 baud, so the effective command rate is somewhat lower than exactly 50 Hz, but it works.

For stopping, I send several zero-RPM frames:

```cpp
buildSpeedFrame(1, 0, frame);

for (int i = 0; i < 15; i++)
{
    sendFrame(frame);
    delay(20);
}
```

## Minimal working ESP32 example

This is a reduced version of the code that successfully ran my motor on a LOLIN D32 using GPIO25:

```cpp
#include <Arduino.h>
#include "soc/soc.h"
#include "soc/gpio_reg.h"

#define BUS_PIN 25
#define BUS_MASK (1UL << BUS_PIN)

const uint16_t BIT_US = 26;
const uint8_t MOTOR_ID = 1;

inline void busHigh()
{
    REG_WRITE(GPIO_ENABLE_W1TS_REG, BUS_MASK);
}

inline void busRelease()
{
    REG_WRITE(GPIO_ENABLE_W1TC_REG, BUS_MASK);
}

uint8_t crc8Maxim(const uint8_t *data, uint8_t len)
{
    uint8_t crc = 0;

    for (uint8_t i = 0; i < len; i++)
    {
        crc ^= data[i];

        for (uint8_t j = 0; j < 8; j++)
            crc = (crc & 1) ? (crc >> 1) ^ 0x8C : crc >> 1;
    }

    return crc;
}

inline void sendByte(uint8_t b)
{
    // Start
    busHigh();
    delayMicroseconds(BIT_US);

    // Data, LSB first
    for (uint8_t i = 0; i < 8; i++)
    {
        if (b & 1)
            busRelease();
        else
            busHigh();

        delayMicroseconds(BIT_US);
        b >>= 1;
    }

    // Stop
    busRelease();
    delayMicroseconds(BIT_US);
}

void sendFrame(const uint8_t *frame)
{
    busRelease();
    delayMicroseconds(BIT_US * 2);

    noInterrupts();

    for (uint8_t i = 0; i < 10; i++)
        sendByte(frame[i]);

    interrupts();

    busRelease();
}

void buildModeFrame(uint8_t mode, uint8_t *f)
{
    f[0] = MOTOR_ID;
    f[1] = 0xA0;
    f[2] = mode;

    for (int i = 3; i <= 8; i++)
        f[i] = 0;

    f[9] = crc8Maxim(f, 9);
}

void buildSpeedFrame(float rpm, uint8_t *f)
{
    int16_t speed = rpm * 10.0f;

    f[0] = MOTOR_ID;
    f[1] = 0x64;
    f[2] = (speed >> 8) & 0xFF;
    f[3] = speed & 0xFF;

    for (int i = 4; i <= 8; i++)
        f[i] = 0;

    f[9] = crc8Maxim(f, 9);
}

void setup()
{
    Serial.begin(115200);

    // Output latch stays HIGH.
    // GPIO direction determines whether the bus is driven.
    REG_WRITE(GPIO_OUT_W1TS_REG, BUS_MASK);

    busRelease();

    delay(1000);

    uint8_t frame[10];

    // Enable
    buildModeFrame(0x08, frame);
    sendFrame(frame);

    delay(300);

    // Speed mode
    buildModeFrame(0x02, frame);
    sendFrame(frame);

    delay(300);

    // 10 RPM for 3 seconds
    buildSpeedFrame(10.0f, frame);

    uint32_t start = millis();

    while (millis() - start < 3000)
    {
        sendFrame(frame);
        delay(20);
    }

    // Stop
    buildSpeedFrame(0, frame);

    for (int i = 0; i < 15; i++)
    {
        sendFrame(frame);
        delay(20);
    }

    Serial.println("Done");
}

void loop()
{
}
```

## What did not work

For reference, I tried quite a few incorrect approaches before finding the working one:

```text
USB-RS485 adapter
RS485 A/B reversed
115200 baud
9600
19200
38400 over RS485
57600
115200
230400
460800
921600
Modbus RTU scanning
DDSM-style frames sent through RS485
```

None produced any RX response.

That was because the physical interface was wrong.

The product listing's “485” description appears to be misleading, at least for the unit I received.

## Arduino vs ESP32 results

My final results were:

```text
Arduino Uno
Bus pin: D2
Logic level: 5 V
Result: Working

ESP32 LOLIN D32
Bus pin: GPIO18
Logic level: 3.3 V
Result: Did not work on my board

ESP32 LOLIN D32
Bus pin: GPIO25
Logic level: 3.3 V
Result: Working
```

The GPIO18 failure may be board-specific, pin-specific, or related to the low-level GPIO implementation. I did not investigate it further after GPIO25 worked.

The important result is that **3.3 V GPIO signaling is sufficient for the unit I tested**.

## Final conclusion

The FOC65LiPo motor I received is best described as:

> A DDSM400/DDSM210-compatible integrated FOC hub motor using a 38400-bps, 10-byte, CRC-8/MAXIM, inverted single-wire half-duplex serial protocol.

Despite being advertised as “485”, it does not behave like a normal two-wire RS485 device.

It can be controlled directly from a microcontroller GPIO without a dedicated motor interface board, at least with the hardware I tested.

The working configuration was:

```text
FOC65LiPo motor
        |
        | White single-wire bus
        |
ESP32 GPIO25
        |
Common GND

38400 baud
8N1
Inverted single-wire UART
10-byte frame
CRC-8/MAXIM
Repeated speed commands
```

Hopefully this saves someone else several hours of trying random RS485 settings.

---#include <Arduino.h>

// ============================================================
// DDSM-style single-wire motor test
// Arduino UNO
//
// Motor BUS  : D2
// Bus baud   : 38400
// PC Serial  : 115200
//
// Wiring:
// Motor RED    -> Battery +
// Motor BLACK  -> Battery - AND Arduino GND
// Motor WHITE  -> Arduino D2
// Motor YELLOW -> Not connected
// ============================================================


// ------------------------------------------------------------
// D2 = ATmega328P PORTD bit 2
// ------------------------------------------------------------

#define BUS_BIT PD2

const uint16_t BIT_US = 26;   // 1 / 38400 = 26.04 us

uint8_t motorId = 1;


// ============================================================
// BUS PHYSICAL LAYER
//
// Observed idle state = LOW
//
// Inverted UART:
// logical START(0) -> physical HIGH
// logical 0        -> physical HIGH
// logical 1        -> physical LOW
// logical STOP(1)  -> physical LOW
//
// IMPORTANT:
// HIGH is actively driven.
// LOW is achieved by releasing the line as INPUT.
// ============================================================

inline void busHigh()
{
  // Set output latch HIGH first
  PORTD |= _BV(BUS_BIT);

  // Then enable output
  DDRD |= _BV(BUS_BIT);
}


inline void busRelease()
{
  // Input mode
  DDRD &= ~_BV(BUS_BIT);

  // Internal pull-up OFF
  PORTD &= ~_BV(BUS_BIT);
}


inline bool busIsHigh()
{
  return (PIND & _BV(BUS_BIT)) != 0;
}


// ============================================================
// CRC-8/MAXIM
// Polynomial reflected: 0x8C
// ============================================================

uint8_t crc8Maxim(const uint8_t *data, uint8_t len)
{
  uint8_t crc = 0;

  for (uint8_t i = 0; i < len; i++)
  {
    crc ^= data[i];

    for (uint8_t j = 0; j < 8; j++)
    {
      if (crc & 0x01)
      {
        crc = (crc >> 1) ^ 0x8C;
      }
      else
      {
        crc >>= 1;
      }
    }
  }

  return crc;
}


// ============================================================
// TX
// ============================================================

void sendByteInv(uint8_t b)
{
  noInterrupts();

  // Start bit
  busHigh();
  delayMicroseconds(BIT_US);

  // 8 data bits, LSB first
  for (uint8_t i = 0; i < 8; i++)
  {
    if (b & 0x01)
    {
      // logical 1 -> physical LOW
      busRelease();
    }
    else
    {
      // logical 0 -> physical HIGH
      busHigh();
    }

    delayMicroseconds(BIT_US);

    b >>= 1;
  }

  // Stop bit
  busRelease();
  delayMicroseconds(BIT_US);

  interrupts();
}


void sendFrameRaw(const uint8_t *frame)
{
  // Ensure idle before transmission
  busRelease();

  delayMicroseconds(BIT_US * 2);

  for (uint8_t i = 0; i < 10; i++)
  {
    sendByteInv(frame[i]);
  }

  // Release bus immediately for motor response
  busRelease();
}


// ============================================================
// RX
// ============================================================

bool readByteInv(uint8_t &value, unsigned long timeoutUs)
{
  unsigned long start = micros();

  // Idle is LOW.
  // Wait for HIGH start bit.
  while (!busIsHigh())
  {
    if ((unsigned long)(micros() - start) >= timeoutUs)
    {
      return false;
    }
  }

  noInterrupts();

  // Move to center of first data bit.
  // 1.5 bit times ~= 39 us
  delayMicroseconds(39);

  uint8_t result = 0;

  for (uint8_t i = 0; i < 8; i++)
  {
    bool physicalHigh = busIsHigh();

    // Inverted bus
    bool logicalOne = !physicalHigh;

    if (logicalOne)
    {
      result |= (1 << i);
    }

    delayMicroseconds(BIT_US);
  }

  interrupts();

  value = result;

  return true;
}


int readReply(uint8_t *buf)
{
  for (uint8_t i = 0; i < 10; i++)
  {
    unsigned long timeout;

    if (i == 0)
    {
      // Wait longer for first reply byte
      timeout = 10000UL;
    }
    else
    {
      timeout = 1500UL;
    }

    if (!readByteInv(buf[i], timeout))
    {
      return i;
    }
  }

  return 10;
}


// ============================================================
// FRAME BUILDERS
// ============================================================

void buildModeFrame(uint8_t mode, uint8_t *f)
{
  f[0] = motorId;
  f[1] = 0xA0;
  f[2] = mode;

  for (uint8_t i = 3; i <= 8; i++)
  {
    f[i] = 0;
  }

  f[9] = crc8Maxim(f, 9);
}


void buildSpeedFrame(float rpm, uint8_t *f)
{
  // Protocol uses 0.1 RPM units
  int16_t speedValue = (int16_t)(rpm * 10.0f);

  f[0] = motorId;
  f[1] = 0x64;

  f[2] = (speedValue >> 8) & 0xFF;
  f[3] = speedValue & 0xFF;

  for (uint8_t i = 4; i <= 8; i++)
  {
    f[i] = 0;
  }

  f[9] = crc8Maxim(f, 9);
}


void buildQueryFrame(uint8_t command, uint8_t *f)
{
  f[0] = motorId;
  f[1] = command;

  for (uint8_t i = 2; i <= 8; i++)
  {
    f[i] = 0;
  }

  f[9] = crc8Maxim(f, 9);
}


// ============================================================
// DEBUG PRINT
// ============================================================

void printFrame(const uint8_t *frame, int len)
{
  for (int i = 0; i < len; i++)
  {
    if (frame[i] < 0x10)
    {
      Serial.print('0');
    }

    Serial.print(frame[i], HEX);
    Serial.print(' ');
  }

  Serial.println();
}


// ============================================================
// TRANSACTION WITH RX
// ============================================================

bool transact(uint8_t *tx)
{
  uint8_t rx[10];

  Serial.print("TX: ");
  printFrame(tx, 10);

  Serial.flush();

  sendFrameRaw(tx);

  int count = readReply(rx);

  if (count == 0)
  {
    Serial.println("RX: NONE");
    return false;
  }

  Serial.print("RX: ");
  printFrame(rx, count);

  if (count == 10)
  {
    uint8_t calculatedCRC = crc8Maxim(rx, 9);

    if (calculatedCRC == rx[9])
    {
      Serial.println("CRC: OK");
    }
    else
    {
      Serial.println("CRC: BAD");
    }
  }
  else
  {
    Serial.print("Partial RX: ");
    Serial.print(count);
    Serial.println(" bytes");
  }

  return (count == 10);
}


// ============================================================
// SEND ONLY
//
// Used for continuous speed command.
// Does not wait for reply, so command repetition is faster.
// ============================================================

void sendOnly(uint8_t *frame)
{
  sendFrameRaw(frame);
}


// ============================================================
// MOTOR COMMANDS
// ============================================================

void enableMotor()
{
  uint8_t frame[10];

  buildModeFrame(0x08, frame);

  Serial.println("ENABLE");

  transact(frame);
}


void disableMotor()
{
  uint8_t frame[10];

  buildModeFrame(0x09, frame);

  Serial.println("DISABLE");

  transact(frame);
}


void speedMode()
{
  uint8_t frame[10];

  buildModeFrame(0x02, frame);

  Serial.println("SPEED MODE");

  transact(frame);
}


void queryMode()
{
  uint8_t frame[10];

  buildQueryFrame(0x75, frame);

  Serial.println("QUERY MODE");

  transact(frame);
}


void queryFeedback()
{
  uint8_t frame[10];

  buildQueryFrame(0x74, frame);

  Serial.println("QUERY FEEDBACK");

  transact(frame);
}


// One-shot speed command
void setRPMOnce(float rpm)
{
  uint8_t frame[10];

  buildSpeedFrame(rpm, frame);

  Serial.print("RPM command: ");
  Serial.println(rpm);

  transact(frame);
}


// ============================================================
// CONTINUOUS SPEED COMMAND
//
// Sends command repeatedly.
// Needed because motor may stop when command stream disappears.
// ============================================================

void runRPM(float rpm, unsigned long durationMs)
{
  uint8_t frame[10];

  buildSpeedFrame(rpm, frame);

  Serial.print("RUN ");
  Serial.print(rpm);
  Serial.print(" RPM for ");
  Serial.print(durationMs);
  Serial.println(" ms");

  unsigned long start = millis();

  while ((millis() - start) < durationMs)
  {
    sendOnly(frame);

    // Around 40~50 Hz including frame TX time
    delay(20);
  }
}


// ============================================================
// STOP
// ============================================================

void stopMotor()
{
  uint8_t frame[10];

  buildSpeedFrame(0, frame);

  Serial.println("STOP");

  // Send stop command several times
  for (uint8_t i = 0; i < 15; i++)
  {
    sendOnly(frame);
    delay(20);
  }
}


// ============================================================
// SAFE AUTOMATIC TEST
//
// Enable
// -> Speed mode
// -> 10 RPM continuously for 3 seconds
// -> Stop
//
// Does NOT disable at the end initially.
// This makes it easier to test additional commands.
// ============================================================

void safeTest()
{
  Serial.println();
  Serial.println("==============================");
  Serial.println("10 RPM CONTINUOUS TEST");
  Serial.println("==============================");

  enableMotor();

  delay(300);

  speedMode();

  delay(300);

  runRPM(10.0f, 3000);

  stopMotor();

  Serial.println("==============================");
  Serial.println("TEST COMPLETE");
  Serial.println("==============================");
}


// ============================================================
// DIRECTION TEST
// ============================================================

void directionTest()
{
  Serial.println();
  Serial.println("==============================");
  Serial.println("DIRECTION TEST");
  Serial.println("==============================");

  enableMotor();

  delay(300);

  speedMode();

  delay(300);

  Serial.println("Forward 10 RPM");
  runRPM(10.0f, 2000);

  stopMotor();

  delay(500);

  Serial.println("Reverse 10 RPM");
  runRPM(-10.0f, 2000);

  stopMotor();

  Serial.println("==============================");
  Serial.println("DIRECTION TEST COMPLETE");
  Serial.println("==============================");
}


// ============================================================
// HELP
// ============================================================

void printHelp()
{
  Serial.println();
  Serial.println("=====================================");
  Serial.println("DDSM SINGLE-WIRE MOTOR TEST");
  Serial.println("=====================================");
  Serial.println();
  Serial.println("1 = Motor ID 1");
  Serial.println("2 = Motor ID 2");
  Serial.println();
  Serial.println("q = Query mode");
  Serial.println("f = Query feedback");
  Serial.println();
  Serial.println("e = Enable");
  Serial.println("m = Speed mode");
  Serial.println("d = Disable");
  Serial.println();
  Serial.println("+ = One-shot +10 RPM");
  Serial.println("- = One-shot -10 RPM");
  Serial.println("0 = Stop");
  Serial.println();
  Serial.println("t = 10 RPM for 3 seconds");
  Serial.println("r = Forward/reverse test");
  Serial.println();
  Serial.println("h = Show help");
  Serial.println();
}


// ============================================================
// SETUP
// ============================================================

void setup()
{
  // Bus idle / released
  busRelease();

  Serial.begin(115200);

  delay(1500);

  Serial.println();
  Serial.println("DDSM-style motor controller");
  Serial.println("Arduino UNO");
  Serial.println();
  Serial.println("Motor BUS : D2");
  Serial.println("BUS baud  : 38400");
  Serial.println("PC baud   : 115200");

  printHelp();
}


// ============================================================
// LOOP
// ============================================================

void loop()
{
  if (!Serial.available())
  {
    return;
  }

  char c = Serial.read();

  switch (c)
  {
    case '1':
      motorId = 1;
      Serial.println("Motor ID = 1");
      break;


    case '2':
      motorId = 2;
      Serial.println("Motor ID = 2");
      break;


    case 'q':
      queryMode();
      break;


    case 'f':
      queryFeedback();
      break;


    case 'e':
      enableMotor();
      break;


    case 'm':
      speedMode();
      break;


    case '+':
      setRPMOnce(10.0f);
      break;


    case '-':
      setRPMOnce(-10.0f);
      break;


    case '0':
      stopMotor();
      break;


    case 'd':
      disableMotor();
      break;


    case 't':
      safeTest();
      break;


    case 'r':
      directionTest();
      break;


    case 'h':
      printHelp();
      break;
  }
}

#include <Arduino.h>
#include "soc/soc.h"
#include "soc/gpio_reg.h"

// =====================================================
// LOLIN D32 / ESP32
// Motor WHITE -> GPIO18
// Motor BLACK -> ESP32 GND + Battery -
// Motor RED   -> Battery +
// Motor YELLOW -> NC
// =====================================================

#define BUS_PIN 18
#define BUS_MASK (1UL << BUS_PIN)

const uint32_t BIT_US = 26;     // 38400 baud
uint8_t motorId = 1;


// =====================================================
// Physical bus
//
// HIGH = GPIO actively drives 3.3 V
// LOW  = GPIO released (Hi-Z)
//
// Motor bus idle observed LOW.
// =====================================================

inline void busHigh()
{
  // Output value is already HIGH.
  // Just enable output driver.
  REG_WRITE(GPIO_ENABLE_W1TS_REG, BUS_MASK);
}

inline void busRelease()
{
  // Disable output driver -> Hi-Z
  REG_WRITE(GPIO_ENABLE_W1TC_REG, BUS_MASK);
}


// =====================================================
// CRC-8/MAXIM
// =====================================================

uint8_t crc8Maxim(const uint8_t *data, uint8_t len)
{
  uint8_t crc = 0;

  for (uint8_t i = 0; i < len; i++)
  {
    crc ^= data[i];

    for (uint8_t j = 0; j < 8; j++)
    {
      if (crc & 0x01)
        crc = (crc >> 1) ^ 0x8C;
      else
        crc >>= 1;
    }
  }

  return crc;
}


// =====================================================
// Send one byte
//
// Inverted single-wire UART
//
// Physical HIGH = logical 0
// Physical LOW  = logical 1
// =====================================================

inline void sendByte(uint8_t b)
{
  // START bit = logical 0 = physical HIGH
  busHigh();
  delayMicroseconds(BIT_US);

  // 8 data bits, LSB first
  for (uint8_t i = 0; i < 8; i++)
  {
    if (b & 0x01)
      busRelease();   // logical 1
    else
      busHigh();      // logical 0

    delayMicroseconds(BIT_US);

    b >>= 1;
  }

  // STOP bit = logical 1 = physical LOW
  busRelease();
  delayMicroseconds(BIT_US);
}


// =====================================================
// IMPORTANT
//
// Entire 10-byte packet is transmitted with interrupts
// disabled. No RTOS scheduling gap between bytes.
// =====================================================

void sendFrame(const uint8_t *frame)
{
  busRelease();

  delayMicroseconds(BIT_US * 2);

  noInterrupts();

  for (uint8_t i = 0; i < 10; i++)
    sendByte(frame[i]);

  interrupts();

  busRelease();
}


// =====================================================
// Frame builders
// =====================================================

void buildModeFrame(uint8_t mode, uint8_t *f)
{
  f[0] = motorId;
  f[1] = 0xA0;
  f[2] = mode;

  for (int i = 3; i <= 8; i++)
    f[i] = 0;

  f[9] = crc8Maxim(f, 9);
}


void buildSpeedFrame(float rpm, uint8_t *f)
{
  int16_t value = (int16_t)(rpm * 10.0f);

  f[0] = motorId;
  f[1] = 0x64;
  f[2] = (value >> 8) & 0xFF;
  f[3] = value & 0xFF;

  for (int i = 4; i <= 8; i++)
    f[i] = 0;

  f[9] = crc8Maxim(f, 9);
}


// =====================================================
// Commands
// =====================================================

void enableMotor()
{
  uint8_t f[10];

  buildModeFrame(0x08, f);

  Serial.println("ENABLE");

  sendFrame(f);
}


void speedMode()
{
  uint8_t f[10];

  buildModeFrame(0x02, f);

  Serial.println("SPEED MODE");

  sendFrame(f);
}


void disableMotor()
{
  uint8_t f[10];

  buildModeFrame(0x09, f);

  Serial.println("DISABLE");

  sendFrame(f);
}


void stopMotor()
{
  uint8_t f[10];

  buildSpeedFrame(0, f);

  Serial.println("STOP");

  for (int i = 0; i < 15; i++)
  {
    sendFrame(f);
    delay(20);
  }
}


// =====================================================
// Continuous RPM
// =====================================================

void runRPM(float rpm, uint32_t durationMs)
{
  uint8_t f[10];

  buildSpeedFrame(rpm, f);

  Serial.print("RUN ");
  Serial.print(rpm);
  Serial.println(" RPM");

  uint32_t start = millis();

  while ((millis() - start) < durationMs)
  {
    sendFrame(f);

    // packet itself takes ~2.6 ms
    delay(17);
  }
}


// =====================================================
// Test
// =====================================================

void testMotor()
{
  Serial.println();
  Serial.println("====================");
  Serial.println("MOTOR TEST");
  Serial.println("====================");

  enableMotor();

  delay(300);

  speedMode();

  delay(300);

  runRPM(10.0f, 3000);

  stopMotor();

  Serial.println("TEST DONE");
}


// =====================================================
// Setup
// =====================================================

void setup()
{
  Serial.begin(115200);

  // Set GPIO output latch HIGH permanently.
  // Actual driving is controlled by output-enable.
  REG_WRITE(GPIO_OUT_W1TS_REG, BUS_MASK);

  busRelease();

  delay(1500);

  Serial.println();
  Serial.println("ESP32 DDSM TEST");
  Serial.println("BUS = GPIO18");
  Serial.println();
  Serial.println("1 = ID 1");
  Serial.println("2 = ID 2");
  Serial.println("t = test 10 RPM");
  Serial.println("0 = stop");
  Serial.println("d = disable");
}


// =====================================================
// Loop
// =====================================================

void loop()
{
  if (!Serial.available())
    return;

  char c = Serial.read();

  if (c == '1')
  {
    motorId = 1;
    Serial.println("ID = 1");
  }

  else if (c == '2')
  {
    motorId = 2;
    Serial.println("ID = 2");
  }

  else if (c == 't')
  {
    testMotor();
  }

  else if (c == '0')
  {
    stopMotor();
  }

  else if (c == 'd')
  {
    disableMotor();
  }
}![alt](url)
