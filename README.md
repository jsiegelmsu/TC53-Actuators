# ECMA-419 Actuators

This proposal adds an Actuator Class Pattern to [ECMA-419](https://419.ecma-international.org/4.0/index.html). It builds on the Peripheral Class Pattern. A script can specify a target, a change, a rate or an effort. It can also read the available values and stop the actuator. The driver generates the signals that operate the device.

| Document | Contents |
|---|---|
| [Actuator Class Pattern](ECMA-419-Actuators.md) | The [common interface](ECMA-419-Actuators.md#1-actuator-class-pattern) and [four classes](ECMA-419-Actuators.md#2-actuator-classes) for servos, DC motors and stepper motors |
| [Recommendations and best practices](Actuator-Best-Practices.md) | How to choose a command, interpret feedback and [recover from faults](Actuator-Best-Practices.md#5-faults-and-recovery) |
| [Examples and suggested implementations](Actuator-Examples.md) | Examples for [servos and DC motors](Actuator-Examples.md#1-servos-and-dc-motors), [stepper motors](Actuator-Examples.md#2-stepper-motors) and [other devices](Actuator-Examples.md#3-additional-examples), plus [driver code](Actuator-Examples.md#4-implementation-examples) |

[Conformance](ECMA-419-Actuators.md#conformance) applies to each class separately. For example, a driver that implements only `Stepper` must meet the requirements of the Actuator Class Pattern, the [Stepper class](ECMA-419-Actuators.md#24-stepper-motor) and any optional features it supports. All examples, recommendations and suggested implementations are informative.

To see how feedback affects a move, compare two requests for step 800. The [dial driver](Actuator-Examples.md#21-a-dial-without-an-encoder) counts pulses. The [axis controller](Actuator-Examples.md#23-measured-arrival) checks that the shaft stays within half a step of step 800 for 50 ms. Both apply a hold before reporting success.
