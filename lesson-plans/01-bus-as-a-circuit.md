# 01 The bus as a circuit

**[Open the interactive module](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/01-bus-as-a-circuit/)** | Days 1 and 2, about 5 hours

## The job

A shop wants to tap a hydraulic lift controller into a service truck’s CAN bus on a 4 m branch, with a third terminator built in. Approve it, reject it, or approve it with changes.

## What you hand in

- [ ] Bus resistance before and after the new controller
- [ ] What the third terminator does to signal voltage
- [ ] Whether a 4 m branch is acceptable, by the rule and on the bench
- [ ] Timing margin at 500 kbit/s
- [ ] A recommendation backed by numbers

## Read first

- [TI SLLA270](../sources/ti-slla270-can-physical-layer.pdf), pp. 4–7, 9–10, 12–14
- [Bosch, The Configuration of the CAN Bit Timing](https://community.nxp.com/pwmxy87654/attachments/pwmxy87654/8bit/19248/1/Bosch_The%20Configuration%20of%20the%20CAN%20Bit%20Timing.pdf), pp. 2–3
- [TI SN65HVD233 datasheet](https://www.ti.com/lit/ds/symlink/sn65hvd233.pdf), pp. 7–9, 24–25

## Labs and work orders

1. **[What the ohmmeter can and can’t tell you](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/01-bus-as-a-circuit/#lab1)**: Find the bus resistance with 1, 2 and 3 terminators, and find a fault this test misses.
2. **[Watching a 0 let go](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/01-bus-as-a-circuit/#lab2)**: Measure how long the bus takes to settle with two terminators and with one, then judge the branch.
3. **[Can the farthest module answer in time?](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/01-bus-as-a-circuit/#lab3)**: Find the longest cable at 500 kbit/s and explain TI’s length table.
4. **[Choosing with a datasheet](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/01-bus-as-a-circuit/#sheet)**: Pick a slope resistor for the lift controller using datasheet limits only.
5. **[Work orders: trucks with something wrong](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/01-bus-as-a-circuit/#wo)**: Name each fault and the measurement that proves it. One bus is healthy.

## Build it: MATLAB and Simulink

Optional. Each module lists test cases with known answers.

1. Static bus: resistance and signal voltage against number of modules
2. Lumped edge in Simulink, one integrator
3. The line as a 48-section ladder, 97 states
4. Find where the simple RC model fails
5. Bit timing calculator
6. Reproduce TI Figure 17
