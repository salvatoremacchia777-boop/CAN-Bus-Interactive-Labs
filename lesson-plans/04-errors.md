# 04 When it goes wrong

**[Open the interactive module](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/04-errors/)** | Days 7 and 8, about 5 hours

## The job

The lift module goes silent a few times a day and its log says bus off. The maker suggests restarting as fast as possible, forever. Decide what the restart setting should be, and what to check on the truck first.

## What you hand in

- [ ] What bus off means and how a module gets there
- [ ] How often errors must happen before it goes bus off
- [ ] A restart setting that meets all four fleet requirements
- [ ] What to test on the truck before blaming the module

## Read first

- [Bosch CAN Specification 2.0](../sources/bosch-can-specification-2.0.pdf), Part A, pp. 16–17, 23–26
- [TI SPRACE5](https://ti.com/lit/SPRACE5), pp. 9–10, 14

## Labs and work orders

1. **[One bad bit, three witnesses](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/04-errors/#five)**: Produce all five error types and work out who misread the bit.
2. **[How bad is bad enough?](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/04-errors/#walk)**: Find the error rate where bus off goes from nearly impossible to certain.
3. **[Choose how it comes back](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/04-errors/#policy)**: Meet all four fleet requirements with one setting.
4. **[Read the chip](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/04-errors/#regs)**: Decode TI F28379D status and error registers by hand.
5. **[Work orders: quiet and complaining modules](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/04-errors/#wo)**: Find the real cause without replacing a good part.

## Build it: MATLAB and Simulink

Optional. Each module lists test cases with known answers.

1. State chart: error active, passive, bus off
2. Straight failures
3. A node alone on the bus
4. Random failures, compared with exact answers
5. Restart policy with a give-up state
6. Register reader
