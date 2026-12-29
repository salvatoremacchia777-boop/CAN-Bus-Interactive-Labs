# 03 Who goes first

**[Open the interactive module](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/03-timing/)** | Days 5 and 6, about 5 hours

## The job

The supplier wants to add six fast messages. The brake request must arrive within 2 ms, every time. They say the bus load stays under 80 %, so it’s fine. Approve the update, or tell them what to change.

## What you hand in

- [ ] Bus load before and after
- [ ] The brake message’s worst-case delay before and after
- [ ] Whether “under 80 %” is a good enough reason
- [ ] A change that keeps every message on time, with numbers

## Read first

- [Bosch CAN Specification 2.0](../sources/bosch-can-specification-2.0.pdf), Part A, pp. 6–7
- [Davis and others, CAN schedulability analysis (2007)](https://link.springer.com/article/10.1007/s11241-007-9012-7), pp. 248–254

## Labs and work orders

1. **[Three modules start at the same moment](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/03-timing/#arb)**: Explain exactly how the lowest ID wins, and what happens if two IDs match.
2. **[Fill the bus and watch the line form](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/03-timing/#sched)**: See how load, timing and priority each affect the brake message.
3. **[Calculate the worst case, then try to beat it](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/03-timing/#worst)**: Find a design where no message can ever be late.
4. **[Read the paper that found the mistake](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/03-timing/#paper)**: Reproduce the paper’s three-message result by hand.
5. **[Work orders: slow buses](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/03-timing/#wo)**: Find who or what is causing the delay.

## Build it: MATLAB and Simulink

Optional. Each module lists test cases with known answers.

1. Arbitration function
2. Bus load and response times
3. A bus simulator
4. Compare it with the calculation over 1,000 random starts
5. The corrected 2007 method
6. ID advisor that sorts messages by deadline
