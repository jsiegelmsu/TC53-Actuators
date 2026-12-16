# Actuator examples and suggested implementations

All examples and suggested implementations in this document are informative. The [specification](ECMA-419-Actuators.md) defines the four classes used in the [servo and DC motor examples](#1-servos-and-dc-motors) and the [stepper motor examples](#2-stepper-motors). [Additional examples](#3-additional-examples) show other uses of the pattern, including a stepper motor with a separate driver peripheral. The [implementation examples](#4-implementation-examples) show how a driver can perform selected operations.

Each example stands alone. The application supplies any connections, instances and reporting functions omitted from the code. Pin assignments, calibration values and fault responses apply only to the devices shown. See the [best practices guide](Actuator-Best-Practices.md) for advice on choosing settings.

## 1 Servos and DC motors

### 1.1 Positional servo

This servo turns from 0 to π radians. A pulse width of 1,000 microseconds selects zero. A width of 2,000 microseconds selects π. All three interfaces below use the same endpoints, zero and direction of rotation.

~~~js
import device from "embedded:provider/builtin";
import PWM from "embedded:io/pwm";

let servo = new device.actuator.PositionalServo({
    io: PWM, pin: 8, hz: 50,
    calibration: {
        minAngle: 0, maxAngle: Math.PI,
        pulseAtMin: 1000, pulseAtMax: 2000
    }
});
servo.rotate(Math.PI / 2);    // Request 90° with a pulse width of 1,500 microseconds.
let state = servo.read();     // {commanded: {angle: Math.PI / 2}}
~~~

The [positional servo](ECMA-419-Actuators.md#21-positional-servo) controls its shaft angle internally. If a load stops the shaft at 60°, `state.commanded.angle` still contains π/2 radians (90°). This driver omits `state.angle` because it cannot determine the shaft angle. It does not accept a completion callback.

With this calibration, [Johnny-Five](https://johnny-five.io/api/servo/) uses `servo.to(90)` and [CircuitPython](https://docs.circuitpython.org/projects/motor/en/latest/_modules/adafruit_motor/servo.html) uses `servo.angle = 90` to request the same angle as `servo.rotate(Math.PI / 2)`.

In Johnny-Five, `servo.to(90, 500)` specifies a duration of 500 milliseconds. To calculate the average rate, the script also needs the starting angle. CircuitPython calculates the angle it returns from the PWM duty cycle. Neither elapsed time nor duty cycle confirms that the shaft reached 90°.

A second driver supports speed and acceleration settings. It knows the servo starts at zero. The script requests a half turn at π/2 radians per second and limits acceleration to π radians per second squared.

~~~js
servo.configure({motion: {angularSpeed: Math.PI / 2, angularAcceleration: Math.PI}});
servo.rotate(Math.PI);  // Move to the opposite end of this servo's range.
~~~

The rate applies to the angles the driver sends to the servo. Under load, the shaft may turn more slowly.

### 1.2 Continuous rotation servo

The button handler calls `setDrive` when the user presses or releases the button. Pressing the button selects half drive. Releasing it returns the servo to neutral.

~~~js
import device from "embedded:provider/builtin";
import PWM from "embedded:io/pwm";

let wheel = new device.actuator.ContinuousServo({
    io: PWM, pin: 9, hz: 50,
    calibration: {pulseAtMin: 1000, pulseAtNeutral: 1500, pulseAtMax: 2000}
});
function setDrive(pressed) {
    if (pressed)
        wheel.run(0.5);   // Use a pulse width of 1,750 microseconds.
    else
        wheel.stop();     // Return to neutral.
}
~~~

Pulse width sets drive effort on a continuous rotation servo and angle on a positional servo. [Johnny-Five](https://johnny-five.io/api/servo/) uses a servo type option to select continuous rotation. [CircuitPython](https://docs.circuitpython.org/projects/motor/en/latest/api.html) provides a separate class. In these examples, positive effort turns the shaft clockwise.

| Interface | Half drive clockwise | Neutral |
|---|---|---|
| Johnny-Five | `wheel.cw(0.5)` | `wheel.stop()` |
| CircuitPython | `wheel.throttle = 0.5` | `wheel.throttle = 0` |
| ContinuousServo | `wheel.run(0.5)` | `wheel.run(0)` |

### 1.3 DC motor drive and braking

The fan driver uses a PWM input for effort and a Digital input for direction. A low signal enables the driver.

~~~js
import device from "embedded:provider/builtin";
import PWM from "embedded:io/pwm";
import Digital from "embedded:io/digital";

let fan = new device.actuator.DCMotor({
    pwm: {io: PWM, pin: 4, hz: 20000},
    direction: {io: Digital, pin: 5, mode: Digital.Output},
    enable: {io: Digital, pin: 6, mode: Digital.Output, activeLow: true, initialValue: 0}
});
fan.run(-0.5);   // Half drive in reverse.
~~~

A two-input H-bridge can use the `forward` and `reverse` connections of the [DC motor class](ECMA-419-Actuators.md#23-dc-motor). The driver uses the bridge's truth table to select the outputs for braking, coasting and reversing. The script can [check for adjustable braking](ECMA-419-Actuators.md#17-configuration-property) before starting the motor.

This controller increases drive gradually. The script reads the requested and applied effort while the motor accelerates.

~~~js
motor.write({effort: 0.8});      // Equivalent to motor.run(0.8).
let state = motor.read();
if (state && state.commanded && (state.effort !== undefined))
    displayEffort(state.commanded.effort, state.effort);  // Requested and applied effort.
~~~

A reading of `{commanded: {effort: 0.8}, effort: 0.4}` means the script requested 80% of full drive and the controller is applying 40%. Neither value measures torque or speed.

For about half drive in reverse, [Johnny-Five](https://johnny-five.io/api/motor/) uses `motor.reverse(128)` on a scale of 0 to 255. [CircuitPython](https://docs.circuitpython.org/projects/motor/en/latest/api.html) uses `motor.throttle = -0.5`. The corresponding call on a `DCMotor` is `motor.run(-0.5)`.

In Johnny-Five, `motor.release()` releases the brake and resumes the previous drive. On a `DCMotor` that supports `"release"`, `motor.stop({mode: "release"})` disables the driver.

In [CircuitPython](https://docs.circuitpython.org/projects/motor/en/latest/_modules/adafruit_motor/motor.html), `motor.throttle = 0` sets both PWM outputs high to brake. Setting `throttle` to `None` sets both outputs low to coast. On a `DCMotor`, `motor.run(0)` lets the motor coast. To brake, call `motor.stop({mode: "brake"})` if the driver supports it.

### 1.4 Speed regulation under load

The motor controller uses an encoder to regulate shaft speed. The application supplies the IO options in `connection` and the functions `reportFault` and `reportFailure`.

~~~js
import device from "embedded:provider/builtin";

let motor = new device.actuator.DCMotor({
    ...connection,
    onFault(error) {
        reportFault(error.code);  // The instance remains usable.
    },
    onError() {
        reportFailure();          // The instance can no longer be used.
    }
});

motor.rotateAt(5);    // Maintain 5 radians per second using encoder feedback.
~~~

During acceleration, `motor.read()` might return `{commanded: {angularVelocity: 5}, effort: 0.7, angularVelocity: 3.2}`. The shaft is turning at 3.2 radians per second with 70% drive. Once it reaches 5 radians per second, the controller adjusts the drive to maintain that speed as the load changes.

If this controller loses the encoder signal, it disables drive. The `read` method omits `angularVelocity` and `onFault` receives an `Error` with code `"feedback"`. The instance remains usable. When the signal returns, the script must issue a new command to restart the motor.

For the next run, the script uses the [recommended tracking settings](Actuator-Best-Practices.md#recommended-motion-settings). This controller reports speed and applied effort. It disables drive if the speed error exceeds 0.5 radians per second for 200 consecutive milliseconds.

~~~js
motor.configure({motion: {trackingError: 0.5, trackingTime: 200}});
motor.rotateAt(5);   // Regulate the shaft speed at 5 radians per second.
~~~

The controller measures speed every 10 ms. Time zero is the instant the instance accepts the command. The table shows selected readings.

| Time (ms) | Speed (rad/s) | Applied effort | Observation |
|---|---|---|---|
| 0 | 0 | 0.70 | The controller starts the motor. |
| 80 | 3.2 | 0.70 | The motor is accelerating. |
| 120 | 4.5 | 0.52 | The error falls to exactly 0.5 rad/s. The tracking interval ends. |
| 200 | 5.0 | 0.40 | The controller maintains speed at the initial load. |
| 400 | 4.7 | 0.65 | The load increases. The controller increases drive. |
| 500 | 5.0 | 0.60 | The shaft returns to the requested speed. |
| 700 | 4.4 | 1.00 | The load increases again. The error exceeds 0.5 rad/s. |
| 890 | 4.4 | 1.00 | The error has exceeded 0.5 rad/s for 190 ms. |
| 900 | 4.4 | 1.00 | After 200 ms, the controller detects the fault and disables drive. |

The final row shows the effort just before the controller disables drive. The `onFault` callback receives an `Error` with code `"tracking"`.

A reading of 4.5 rad/s at 890 ms would have ended the interval without a fault. Loss of encoder feedback at that point would have ended the operation with code `"feedback"`. After either fault, the script must issue a new command to restart the motor.

## 2 Stepper motors

### 2.1 A dial without an encoder

A stepper motor turns a dial. A low signal enables the driver. Each rising edge of the step signal commands one microstep. The motor has no shaft encoder or stall detector.

~~~js
import device from "embedded:provider/builtin";
import Digital from "embedded:io/digital";

// One revolution requires 200 full steps of 16 microsteps each.
let motor = new device.actuator.Stepper({
    step: {io: Digital, pin: 5, mode: Digital.Output, initialValue: 0},
    direction: {io: Digital, pin: 6, mode: Digital.Output, initialValue: 0},
    enable: {io: Digital, pin: 7, mode: Digital.Output, activeLow: true, initialValue: 0},
    stepsPerRevolution: 200,
    microsteps: 16,
    defaultStop: {mode: "hold"}
});

motor.setOrigin();    // Assign zero to the current position.
motor.rotate(Math.PI / 2, function(error) {  // Request a quarter turn.
    if (error)
        return;

    // The last pulse has ended and the hold is in effect.
    let state = this.read();
    if (state && (state.angle !== undefined))
        displayAngle(state.angle);
});
~~~

At 200 full steps per turn and 16 microsteps per full step, one turn takes 3,200 pulses. A quarter turn takes 800. The driver estimates the angle from the pulse count, so `displayAngle` receives π/2 radians even if the dial jams.

To convert the [step coordinate](ECMA-419-Actuators.md#245-properties-of-the-object-returned-by-read) to an angle, the driver counts from the origin and includes complete turns.

~~~js
// Convert the signed step coordinate to radians.
let angle = 2 * Math.PI * stepPosition / (stepsPerRevolution * microsteps);
~~~

This driver uses a timer and Digital IO. A hardware pulse generator or a separate controller could generate the same pulses. A controller can accept all 800 pulses in advance. The driver waits until the last pulse ends and the hold takes effect before it reports success.

Starting at step 800, `turn(true)` requests another 1,600 steps and targets step 2,400. From the same starting point, `turn(false)` targets step 1,600.

~~~js
function turn(relative) {
    if (relative)
        motor.rotateBy(Math.PI);  // Add half a turn.
    else
        motor.rotate(Math.PI);    // Move to half a turn from zero.
}
~~~

### 2.2 Step rate and acceleration

The dial requires 3,200 steps per turn. This driver supports `stepRate` and `stepAcceleration`.

~~~js
motor.configure({motion: {stepRate: 1600, stepAcceleration: 3200}});
motor.rotateBy(2 * Math.PI);  // Request 3,200 steps at up to 1,600 steps per second.
~~~

With constant acceleration from rest at 3,200 steps per second squared, the driver reaches 1,600 steps per second in 0.5 seconds. It sends 400 pulses while accelerating, 2,400 at the requested rate and 400 while slowing to a stop.

The driver can calculate the pulse intervals in advance. If the script requests a reversal during pulse 300, the driver counts that pulse once, lets it finish and cancels the remaining pulses before reversing. If the hardware cannot cancel them, the driver rejects the new command with code `"state"`. The first move continues. See [stepper commands](ECMA-419-Actuators.md#243-properties-of-the-command-object).

### 2.3 Measured arrival

The axis has a known origin and a default stop mode of `"hold"`. The controller uses shaft feedback to correct position and detect arrival.

The two-second [timeout](ECMA-419-Actuators.md#122-motion-property) includes the time needed to apply the hold. This controller also supports the [recommended settings](Actuator-Best-Practices.md#recommended-motion-settings) for tolerance and settling time.

~~~js
axis.configure({motion: {tolerance: 0.5, settlingTime: 50, timeout: 2000}});
axis.stepTo(800, reportResult);  // Stay within half a step of 800 for 50 ms.
~~~

The measured shaft position must stay between 799.5 and 800.5 steps, inclusive, for 50 ms. Each time it leaves that range, the next reading within the range starts a new interval. If the deadline expires while the move is in progress, `reportResult` receives an `Error` with code `"timeout"`.

In this run, all readings from 180 ms through 240 ms remain within tolerance.

| Time (ms) | Measured position (steps) | Result |
|---|---|---|
| 100 | 799.5 | The settling interval begins. |
| 140 | 800.6 | The shaft leaves the range after 40 ms. |
| 180 | 800.1 | A new interval begins. |
| 230 | 800.3 | The shaft has stayed within tolerance for 50 ms. The controller applies the hold. |
| 240 | 800.3 | The hold is in effect. The driver queues the callback with `null`. |

If the driver cannot apply the hold, the move fails. If the axis loses the hold after the move succeeds, the driver reports a separate fault to `onFault`, if supplied. The completion callback still receives `null`, even if it has yet to run. See [completion](ECMA-419-Actuators.md#244-completion) and [recoverable faults](ECMA-419-Actuators.md#162-recoverable-faults).

### 2.4 One revolution in other libraries

For one clockwise turn of a 200-step motor in full-step mode, [Johnny-Five](https://johnny-five.io/api/stepper/) specifies speed, direction and step count in a single statement.

~~~js
// Request one clockwise turn at 60 revolutions per minute.
motor.rpm(60).cw().step(200, function() {
    console.log("Done");
});
~~~

In [CircuitPython](https://docs.circuitpython.org/projects/motor/en/latest/api.html), each call advances the windings by one step. The time between steps includes the time to run the loop as well as the requested delay.

~~~python
import time
from adafruit_motor import stepper

for _ in range(200):
    motor.onestep(direction=stepper.FORWARD, style=stepper.SINGLE)
    time.sleep(0.005)  # Wait 5 milliseconds between calls.
~~~

With `stepsPerRevolution` set to 200, `motor.rotateBy(2 * Math.PI)` requests one turn at either step size. For a rate of 60 revolutions per minute, the script can request the following values of [`motion.stepRate`](ECMA-419-Actuators.md#122-motion-property).

| Microsteps per full step | One turn | Requested steps per second |
|---|---|---|
| 1 | `motor.stepBy(200)` | 200 |
| 16 | `motor.stepBy(3200)` | 3,200 |

The [Arduino Stepper library](https://github.com/arduino-libraries/Stepper/blob/master/src/Stepper.cpp) uses `setSpeed(60)` for 60 revolutions per minute. The call to `step(200)` returns only after the library has issued all 200 steps. With [AccelStepper](https://www.airspayce.com/mikem/arduino/AccelStepper/classAccelStepper.html), a script calls `moveTo` and then calls `run()` frequently to advance the motor. The [Stepper class](ECMA-419-Actuators.md#24-stepper-motor) times the pulses without further calls from the script.

## 3 Additional examples

The linear actuator, heater, pneumatic cylinder, temperature controller and solenoid illustrate how other classes could use the pattern. Their commands, ranges and connections are specific to these examples. The [driver peripheral example](#33-stepper-motor-with-a-driver-peripheral) uses the `Stepper` class defined in the specification.

### 3.1 Linear actuator

The `LinearActuator` in this example measures extension from the retracted position. The `moveTo(position)` method sets an absolute destination. The `moveBy(displacement)` method requests a change in extension. The equivalent calls are `write({position})` and `write({displacement})`. Positive displacement extends the actuator.

The actuator has a 100 mm stroke. The move fails if the driver detects a stall or an unexpected travel limit. Recalibration invalidates the position reference. The default stop mode is `"release"`.

If the first move succeeds, the script requests another 20 mm of travel from the measured extension. From 25 mm, the new destination is 45 mm.

~~~js
slide.moveTo(0.025, function(error) {  // Move to 25 mm from the retracted position.
    if (error)
        return reportResult(error);

    this.moveBy(0.020, reportResult); // Add 20 mm to reach 45 mm.
});
~~~

At 85 mm, `read()` returns `{position: 0.085}`. Calling `moveBy(0.020)` would set the destination to 105 mm, beyond the end of the stroke. The call throws a `RangeError`.

To start the motor, [Johnny-Five](https://johnny-five.io/api/motor/) uses `motor.forward(128)` and [CircuitPython](https://docs.circuitpython.org/projects/motor/en/latest/api.html) uses `motor.throttle = 0.5`. The application decides when to stop. With `slide.moveTo(0.025)`, the driver stops the motor when the measured extension reaches 25 mm.

### 3.2 Heater

On this `Heater`, `run(effort)` sets the duty cycle from 0 to 1. The equivalent call is `write({effort})`. The optional `effort` reading gives the applied duty cycle. Both `stop()` and `run(0)` end the current pulse and cancel later cycles. The default stop mode is `"release"`.

A duty cycle of 0.25 over four seconds gives one second on and three seconds off.

~~~js
function setHeating(enabled) {
    if (enabled)
        heater.run(0.25);    // Apply power for one second every four seconds.
    else
        heater.stop();       // End the pulse and cancel later cycles.
}
~~~

For a normally open relay, [Johnny-Five](https://johnny-five.io/api/relay/) provides `relay.on()` and `relay.off()`. For an active-high output, [CircuitPython](https://docs.circuitpython.org/en/latest/shared-bindings/digitalio/index.html) uses `relay.value = True` and `relay.value = False`. In both cases, the application times the pulses. With `Heater`, the driver times them. Temperature regulation would require feedback.

### 3.3 Stepper motor with a driver peripheral

A peripheral configures a [TMC2209](https://www.analog.com/en/products/TMC2209.html) over a serial connection. It sets the motor current, microstep setting and stall detection thresholds. The `Stepper` driver uses the same microstep setting, generates the step and direction signals and reads diagnostics from the peripheral.

The [StallGuard4 stall signal](https://www.analog.com/media/en/technical-documentation/data-sheets/TMC2209_datasheet_rev1.09.pdf#page=59) is available in StealthChop mode over a limited range of stepping rates. The driver distinguishes a stall from other conditions reported on the diagnostic pin. It cannot rely on the signal outside that range.

This example assumes that stall detection has been verified at 1,600 steps per second for this motor and driver. The carriage has enough travel to reach that rate before it reaches the reference stop.

The carriage starts with an unknown origin and no configured travel limits. The `atReference` function reads an independent switch at the reference stop.

On a recoverable stall, the driver cancels pending pulses and invalidates the origin. It waits for the carriage to stop before invoking the callback. The callback can then request a move away from the stop. The script waits for the callback before issuing another command.

~~~js
// Use the rate at which stall detection was verified.
carriage.configure({motion: {stepRate: 1600}});

// Search toward the reference stop for up to 3,200 steps.
carriage.stepBy(-3200, function(error) {
    try {
        // Check the switch before assigning the origin.
        if (!error || (error.code !== "stall") || !atReference())
            throw error || new Error("Reference not found");

        this.setOrigin();       // The switch confirms the reference position.
        // Limit travel to steps 0 through 2,400.
        this.configure({limits: {stepPosition: {min: 0, max: 2400}}});
        this.stepTo(800, function(error) {  // Move away from the stop.
            if (error)
                reportFailure(error);
        });
    }
    catch (exception) {
        reportFailure(exception);
    }
});
~~~

The script assigns zero only if the driver reports a stall and the reference switch is active. The stall alone cannot distinguish the reference stop from an obstruction. A stall elsewhere, a timeout or a search that ends without a stall leaves the origin unknown. The completion callback receives the stall error, so the driver does not also invoke `onFault`.

A peripheral can move the shaft independently without generating step pulses. If it does, the [step count](ECMA-419-Actuators.md#245-properties-of-the-object-returned-by-read) alone can no longer determine shaft position.

### 3.4 Pneumatic cylinder

A proportional valve controls a cylinder with a 100 mm stroke. A transducer measures how far the rod extends. The controller accepts the same `position` and `displacement` commands as the [linear actuator](#31-linear-actuator). It maintains the extension as the load changes and between commands. Positive displacement extends the rod.

~~~js
cylinder.moveTo(0.060, function(error) {   // Extend to 60 mm.
    if (error)
        return reportResult(error);

    this.moveBy(-0.010, reportResult);     // Retract 10 mm from the measured position.
});
~~~

If the transducer reads 60 mm when the controller accepts the second command, the new destination is 50 mm. If the transducer fails during the first move, the callback receives an `Error` with code `"feedback"`. The script skips the second move.

With a two-position valve and two end switches, the controller could detect either end of the stroke. The switches cannot locate the rod at 50 mm. A class for that device could offer just the two end positions. The cylinder may remain under pressure after power is removed from the valve coil.

### 3.5 Temperature controller

A controller uses a [heater](#32-heater) and a temperature sensor to maintain the temperature of a plate. In this example, `temperature` sets the target in degrees Celsius. The `temperatureChange` command adds an increment to the temperature measured when the controller accepts the command. The controller maintains the new target until the script replaces or stops the command or a fault ends it.

~~~js
plate.write({temperature: 40});         // Maintain a plate temperature of 40 °C.

function raiseTemperature() {
    plate.write({temperatureChange: 5}); // Add 5 °C to the current measurement.
}
~~~

If the plate is at 32 °C when the controller accepts the request to raise the temperature by 5 °C, the new target is 37 °C. To raise the original target from 40 °C to 45 °C, call `plate.write({temperature: 45})`. This controller needs a valid measurement for a relative change.

The controller could turn the heater on below a lower threshold, turn it off above an upper threshold and leave the output unchanged between them. It could also vary the duty cycle. The script is the same in either case. If the sensor stops providing valid readings, this controller cancels the heater pulses and reports `"feedback"` to `onFault`.

### 3.6 Solenoid

This driver operates a spring-return solenoid with one output. In this example, `run` accepts only 0 and 1. The default stop mode is `"release"`. The driver has no sensor and cannot report when the plunger reaches the end of its stroke.

~~~js
function setLatch(energized) {
    if (energized)
        latch.run(1);      // Energize the coil.
    else
        latch.stop();      // Allow the spring to return the plunger.
}
~~~

A jammed plunger and a moving plunger can give the same `effort` reading. A switch at the latch could confirm whether the plunger reached the end of its stroke.

## 4 Implementation examples

These functions assume that the driver has validated the settings. The driver also handles IO, manages resources, checks commands and invokes callbacks.

### 4.1 Converting angle to pulse width

For a directly connected [positional servo](#11-positional-servo), interpolate between the calibrated endpoints. The calculation also works when a larger angle requires a shorter pulse.

~~~js
function pulseWidth(angle, calibration) {
    const {minAngle, maxAngle, pulseAtMin, pulseAtMax} = calibration;
    const fraction = (angle - minAngle) / (maxAngle - minAngle);
    return pulseAtMin + fraction * (pulseAtMax - pulseAtMin); // Microseconds.
}
~~~

At 50 Hz, the PWM period is 20,000 microseconds. A pulse width of 1,500 microseconds gives a duty cycle of 7.5%. Two different widths may produce the same PWM setting. Check the widths at the actual frequency and resolution before enabling output.

### 4.2 Monitoring a tracking interval

Create a separate monitor for each command using the [recommended tracking settings](Actuator-Best-Practices.md#recommended-motion-settings). For each valid measurement, pass the absolute error and the number of milliseconds since the driver accepted the command. Supply the measurements in time order.

~~~js
function trackingMonitor(threshold, interval) {
    let start;
    return function(magnitude, elapsed) {
        if (magnitude <= threshold) {
            start = undefined;           // Equality ends the interval.
            return false;
        }
        start ??= elapsed;               // The first sample can occur at time zero.
        return elapsed - start >= interval;
    };
}
~~~

In the [speed example](#14-speed-regulation-under-load), the error is `Math.abs(5 - measuredSpeed)`. If the function returns `true`, the driver ends the operation. It discards the monitor when the command changes, the script interrupts the operation or a fault occurs.

Check required feedback before calling the function. Missing or invalid feedback ends the interval. Follow the [feedback rules](ECMA-419-Actuators.md#131-feedback-and-control).

### 4.3 Replacing a command

A driver can keep a separate record for each command it accepts. Save the record when scheduling output. When a device notification arrives, check that the record still belongs to the active command before changing the output or reporting completion.

Suppose the controller reports that a move finished after the script has already replaced it. Ignore the late signal. If the driver had already determined the result before the replacement, deliver that result even if the callback is still pending. A fault that persists can affect the new operation.

If the device reports arrival with a single bit, clear the bit or distinguish the previous signal before using it for the new command. If the driver cannot tell which move set the bit, the bit alone cannot confirm [measured completion](ECMA-419-Actuators.md#161-completion-callback).
