# Recommendations and best practices for actuators

A script asks a stepper motor to turn a dial a quarter turn. The dial jams. The driver sends all 800 pulses and applies the default stop mode, `"hold"`. It cannot detect the jam, so the completion callback receives `null`.

The driver can confirm that it sent the pulses and applied the hold. It cannot tell which mark the pointer indicates.

This guide is informative. The [Actuator Class Pattern](ECMA-419-Actuators.md) defines the interface. The [worked examples](Actuator-Examples.md) show how to use and implement it.

## 1 Choosing a command

Consider a fan that draws air through a filter. The command depends on what the application needs to control.

| Application request | Possible command | What to check |
|---|---|---|
| Apply half drive | `fan.run(0.5)` | How the driver defines full drive |
| Maintain a shaft speed of 5 rad/s | `fan.rotateAt(5)` | Whether the controller can maintain that speed under load |
| Maintain airflow through the filter | Adjust the fan command using a flow sensor | How the pressure drop changes as dust collects |

A clogged filter can reduce airflow even when the fan runs at the requested speed. The script can adjust the requested speed using the flow reading. The motor controller then maintains that speed.

To check which commands a driver supports, inspect `control` in [`configuration`](ECMA-419-Actuators.md#17-configuration-property). Check `stopModes` for stop modes and adjustments. Even a test call such as `rotateAt(0)` can cause the motor to oppose a load. A supported command may still require a position reference or valid feedback.

### Absolute and relative moves

Use an absolute move to point to a mark on a dial. Use a relative move to advance a feed mechanism by one increment.

A relative move starts at the position when the instance accepts the command. In the [replacement example](ECMA-419-Actuators.md#13-write-method), the motor is moving to step 1,000. At step 300, the script requests another 500 steps. The new destination is step 800.

On the [3,200-step dial](Actuator-Examples.md#21-a-dial-without-an-encoder), one degree rounds to nine steps. Repeating that move 360 times gives 3,240 steps, or 4.5° more than one turn. To avoid accumulating rounding errors, specify the absolute angle of each mark. The driver checks both the requested and rounded positions against the travel limits.

## 2 Feedback and completion

A driver can use one encoder to correct a position error, report an angle or detect arrival. Check each use separately.

| Question | Where to look for an angle command |
|---|---|
| Does the controller correct the shaft angle? | `configuration.control.angle` is `"openLoop"` or `"closedLoop"`. The device may perform the correction internally. |
| Is the angle measured or estimated? | Check `configuration.source?.angle` unless the class specifies the source. Call `read()` for the current reading, if available. |
| How does the driver determine completion? | Check `configuration.completion?.angle`. If the entry is absent, omit the callback. |

In the following example, both motors report the angle measured by an encoder. The driver for `monitor` only reports that angle. The controller for `axis` also uses it to correct the shaft position and detect arrival.

~~~js
monitor.configuration.control.angle;     // "openLoop"
monitor.configuration.source.angle;      // "measured"
monitor.configuration.completion.angle;  // "generated"

axis.configuration.control.angle;        // "closedLoop"
axis.configuration.source.angle;         // "measured"
axis.configuration.completion.angle;     // "measured"
~~~

The driver for `monitor` can finish sending pulses even if the encoder shows that the shaft has not reached its destination. The controller for `axis` can correct that error.

Check where the encoder is mounted. If the coupling between the shaft and the pointer slips, an encoder on the motor can report the expected angle even if the pointer never moves.

A [positional servo](Actuator-Examples.md#11-positional-servo) may control the shaft angle internally without reporting the angle or signaling arrival. Calling `read()` more often cannot supply a measurement the servo never sends.

### Interpreting a reading

During speed regulation, a driver may report the requested angular velocity in `commanded.angularVelocity`, the applied drive in `effort` and the measured or estimated angular velocity in `angularVelocity`. For a relative move, `commanded` contains the increment. An omitted property means the value is unavailable. Zero is a valid reading.

If a reading has a timestamp, check its age and resolution. Reading the same cached value twice does not show that the shaft stayed within tolerance between calls.

## 3 Choosing motion settings

A motor with 200 full steps per revolution and 16 microsteps per full step needs 3,200 pulses per turn. For half a turn per second, request 1,600 steps per second. At eight microsteps per full step, the same speed requires 800 steps per second. Changing the step size invalidates the origin.

Choose a rate and acceleration for the load and the distance available. Check that the driver can meet the pulse width and direction timing requirements. On a short move, the driver may have to slow down before it reaches the requested rate. The [worked calculation](Actuator-Examples.md#22-step-rate-and-acceleration) shows how many steps the driver uses to accelerate and decelerate.

The following settings control different quantities.

- `motion.stepRate` sets the requested pulse rate during the constant speed part of a move
- `limits.angularVelocity` limits the rate a script can request with `rotateAt`
- `limits.effort` limits the drive the controller can apply, including corrections under load

Determine the maximum reliable speed of the mechanism separately. Keep any limits for the installation in effect. If the driver changes effort gradually, allow time to reverse or stop. The [effort example](Actuator-Examples.md#13-dc-motor-drive-and-braking) shows how applied drive can lag behind a request. The pattern defines no common setting for how quickly effort changes.

## 4 Arrival, tracking and timeouts

An axis is moving from step 0 to step 800. At one instant the commanded position is step 300 and the encoder reads step 299. The tracking error is one step. The remaining distance is 501 steps.

The [move timeout](ECMA-419-Actuators.md#122-motion-property) is optional. The controller can use fixed criteria for arrival and tracking. For example, a script may set a two-second timeout even if the controller always requires the shaft to stay within tolerance for 50 ms.

### Recommended motion settings

The following names and validation rules are recommendations for drivers that let a script adjust arrival or tracking criteria. They add no conformance requirements. Check `configuration.motion` for supported settings. Check the driver documentation for the quantity and units each name represents.

| Property | Recommended meaning | Factors to consider |
|---|---|---|
| `tolerance` | Maximum absolute position error for measured arrival | Measurement resolution, backlash and accuracy at the load |
| `settlingTime` | Time in milliseconds that the position must stay within `tolerance` | Oscillation and the interval between measurements |
| `trackingError` | Maximum absolute difference between the measured value and the value commanded at that instant | Startup, load changes and feedback delay |
| `trackingTime` | Time in milliseconds that the error must remain above `trackingError` | How long temporary load changes last |

To check [arrival](ECMA-419-Actuators.md#161-completion-callback), compare the measured position with the destination. To check tracking, compare it with the position commanded at the time of measurement. For `Stepper`, express position errors in steps, including fractions of a step. For `PositionalServo`, use radians.

For `rotateAt` on a DC motor, use the absolute difference between requested and measured angular velocity in radians per second. Keep both signs until after subtraction.

Start the tracking interval when the error first exceeds `trackingError`. End the interval if the error falls to or below that value or if a measurement is missing or invalid. If the operation requires that feedback, follow the [feedback rules](ECMA-419-Actuators.md#131-feedback-and-control).

Offer `tolerance` and `settlingTime` only for measured completion. Pair each interval with its threshold. If the script changes only the threshold, keep the current interval or use the driver's default if none is set. If neither the script nor the driver supplies a threshold for an interval, consider throwing a `RangeError`.

Use nonnegative thresholds and intervals. A threshold of zero allows no error. With an interval of zero, one qualifying measurement is enough.

Test the controller at startup and at steady speed. A motor starting from rest may exceed the allowed speed error while it accelerates. The [speed regulation example](Actuator-Examples.md#14-speed-regulation-under-load) shows both cases.

### Choosing a deadline

Allow time for acceleration, travel, settling and any required stop. Check the driver's initial settings and any fixed deadline. Without a deadline, a move can remain in progress indefinitely.

When the driver's deadline expires during a move, the error code is `"timeout"`. If the script uses its own timer and calls `stop()` to interrupt the move, the code is `"interrupted"`. Neither `run` nor `rotateAt` has a completion deadline.

## 5 Faults and recovery

First check whether the instance accepted the request. If a fan is running and a new effort exceeds its limit, the method throws a `RangeError`. The fan continues to run at the previous setting.

Once the instance accepts the request, the [callback rules](ECMA-419-Actuators.md#16-callbacks) apply. If a recoverable fault prevents completion, the driver passes the error to the completion callback, if supplied. Otherwise, it passes the error to `onFault`, if supplied. The driver reports the fault only once. Since `rotateAt` takes no completion callback, supply `onFault` when constructing the motor.

| Observation | What to check |
|---|---|
| A reading disappears | Does the controller need the reading for control or completion? |
| Drive reaches its limit | Can the device still meet the request? Full drive alone does not indicate a stall or tracking fault. |
| The axis loses its hold after a move succeeds | Handle the fault separately. It does not change the result of the move. |
| The encoder signal returns | Check the reference. If the mechanism still needs to move, issue a new command. Clearing a fault does not restart the operation. |
| `onError` runs | The instance can no longer be used. A new instance may need calibration or a new reference. |

Check which faults the driver detects and what happens to the outputs. A driver without shaft feedback can send every pulse while the mechanism is jammed. If a driver disables its outputs when it loses feedback, a suspended load may move.

## 6 Establishing a reference

Calling `setOrigin()` assigns step zero to the current position. Verify the position first. An obstruction can cause the same stall signal as the end of travel.

The [TMC2209 example](Actuator-Examples.md#33-stepper-motor-with-a-driver-peripheral) checks a switch as well as the stall signal. The carriage must have enough travel to reach a rate at which stall detection works. If the carriage starts too close to the stop, use another way to locate the reference.

After a release, check for a step coordinate before requesting an absolute move. A coordinate of zero is valid. If the driver cannot verify the position after release, it invalidates the origin and omits `stepPosition`.

~~~js
if (axis.read()?.stepPosition !== undefined)
    axis.stepTo(800, reportResult);
else
    requestReference();   // Find the reference before assigning step zero.
~~~

Check the travel limits after changing the origin. The numbers stay the same, but the physical positions they describe may change.

## 7 Releasing an actuator

Choose a stop mode for the mechanism. A fan can coast, a wheel may need braking and a vertical axis may need holding effort. Check the [available modes](ECMA-419-Actuators.md#151-values-of-the-mode-property). For a servo, compare what happens at neutral with what happens when the signal disappears.

On a DC motor, `run(0)` lets the motor coast, `stop()` selects the default mode and `rotateAt(0)` asks the controller to maintain zero speed. The controller may apply drive to keep the shaft stationary.

An axis may move under load when the driver stops holding it. Disabling a signal does not disconnect a separate power supply. If communication fails, a driver may be unable to disable a remote output.

Use [`close`](ECMA-419-Actuators.md#18-close-method) to release resources. If `close` is asynchronous, wait for it to complete before reusing the IO connections. Closing an actuator ends any hold. Allow for stored energy, pressure, residual heat and motion after drive is removed.

## 8 Substituting a driver

Before you test a replacement driver, make sure the mechanism can move safely.

1. Verify direction, units, zero, full scale and the initial state of the outputs.
2. Check how each command uses feedback, how it completes and where its readings come from. Compare [counting pulses](Actuator-Examples.md#21-a-dial-without-an-encoder) with [measuring arrival](Actuator-Examples.md#23-measured-arrival).
3. Replace a move in progress. Check the new destination and the order of the two results.
4. Try a request the instance rejects and a command it accepts but cannot complete. Check which output remains active in each case.
5. Check what happens if feedback or the position reference is lost. Test `stop` and `close`. Simulate faults before testing with a load.

Keep device-specific settings in the peripheral that controls the device. For a stepper motor, use the same microstep setting in the peripheral and the actuator. If the peripheral can move the shaft independently, account for that movement before using the previous step count.
