# 02 What a message says

**[Open the interactive module](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/02-messages/)** | Days 3 and 4, about 5 hours

## The job

The lift is installed and its supplier sent a DBC file. The operator says some readings are wrong. Sign off the file, or send back corrected lines.

## What you hand in

- [ ] How long message 2C0 can be, in bits and in time
- [ ] How a damaged message is caught, and how sure you can be
- [ ] Which supplier lines are right and which are wrong
- [ ] Corrected signal lines, checked against the gauges

## Read first

- [Bosch CAN Specification 2.0](../sources/bosch-can-specification-2.0.pdf), Part A, pp. 10–14, 22–23
- [CSS Electronics, CAN DBC file explained](https://csselectronics.com/pages/can-dbc-file-database-intro)

## Labs and work orders

1. **[Build a message, bit by bit](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/02-messages/#frame)**: Find the shortest and longest 8-byte messages.
2. **[Damage it and see who notices](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/02-messages/#breakit)**: Find which check catches what, and whether anything gets through.
3. **[Check the supplier’s file against the gauges](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/02-messages/#decode)**: Decide which of four signal lines are right and correct the rest.
4. **[Read a DBC file by hand](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/02-messages/#sheet)**: Decode five signals with a pencil, including a negative one.
5. **[Work orders: screens that show the wrong thing](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/02-messages/#wo)**: Name the wrong setting from the numbers.

## Build it: MATLAB and Simulink

Optional. Each module lists test cases with known answers.

1. Frame builder with bit stuffing
2. CRC two ways, checked on 1,000 random messages
3. A receiver that finds errors
4. Signal decoder for both byte orders and signs
5. Encoder and round trip
6. Simulink mask for the decoder
