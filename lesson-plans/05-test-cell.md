# 05 From sensor to hand-off

**[Open the interactive module](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/05-test-cell/)** | Days 9 and 10, about 6 hours

## The job

You’re setting up a pump test cell with a data box built on a TI F28379D. Choose the input circuit, the limits and the message, and write a sheet a programmer in another building can work from without calling you.

## What you hand in

- [ ] A divider that protects the pin and gives enough resolution
- [ ] A trip setting with the worst-case peak pressure
- [ ] The pressure message: signal line, ID, period and timeout
- [ ] A complete 15-line hand-off sheet for the flow channel

## Read first

- [TI LAUNCHXL-F28379D user’s guide, SPRUI77](https://ti.com/lit/pdf/sprui77), pp. 8–9, 17
- [TI F28379D datasheet, ADC operating conditions](https://www.ti.com/document-viewer/TMS320F28379D/datasheet/GUID-868DB5BA-B02B-4538-A05A-D2AE58A46345)
- [Beckhoff, NAMUR NE43 basics](https://infosys.beckhoff.com/content/1033/el31xx/4009211275.html)

## Labs and work orders

1. **[Get 5 volts into a 3 volt chip](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/05-test-cell/#input)**: Pick a divider and see how each wiring fault looks to the software.
2. **[Set the limit so the peak stays below it](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/05-test-cell/#trip)**: Find a trip level and hold time that protect the hose without false trips.
3. **[Design the message](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/05-test-cell/#msg)**: Choose step size, length, ID, period and timeout.
4. **[Write the sheet someone else builds from](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/05-test-cell/#sheet)**: Fill in all fifteen lines so nothing is left to guess.
5. **[Work orders: the number on the screen is wrong](https://salvatoremacchia777-boop.github.io/CAN-Bus-Interactive-Labs/modules/05-test-cell/#wo)**: Find where the reading goes wrong between sensor and screen.

## Build it: MATLAB and Simulink

Optional. Each module lists test cases with known answers.

1. Input chain: pressure to counts and back
2. Fault flags for open and shorted wires
3. Trip with hold timer and latch
4. Close the loop with the valve and pressure rise
5. Message with counter and timeout
6. Optional: send a potentiometer reading from a real LaunchPad
