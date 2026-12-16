# Actuator Class Pattern

The Actuator Class Pattern provides access to devices that produce a physical change. A script can turn a shaft, extend a pneumatic cylinder or regulate the temperature of a surface. Depending on the actuator, the script specifies a target, a change, a rate or the effort to apply.

The [Actuator Class Pattern](#1-actuator-class-pattern) defines the common interface. The [Actuator Classes](#2-actuator-classes) provide access to positional servos, continuous rotation servos, DC motors and stepper motors. [Additional examples](#3-additional-examples-informative) illustrate other uses of the pattern.

This specification excludes coordinated motion, timing guarantees and operation in safety-critical systems. The application supplies any IO connections, instances and helper functions omitted from an example.

## Conformance

The Actuator Class Pattern and Actuator Classes sections are normative except for examples.

An implementation of an Actuator Class must conform to the Actuator Class Pattern and meet the requirements for that class. An implementation need not provide all four classes. It may provide additional classes that conform to the Actuator Class Pattern.

If an implementation supports an optional feature, it must meet the requirements for that feature.

All examples, the accompanying recommendations and the suggested implementations are informative.

## 1 Actuator Class Pattern

The Actuator Class Pattern builds on the [Peripheral Class Pattern](https://419.ecma-international.org/4.0/index.html#peripheral-class-pattern) in [ECMA-419, fourth edition](https://419.ecma-international.org/4.0/index.html). The Actuator Class Pattern is purely abstract and cannot be instantiated directly. Each actuator class specifies the commands it supports and the values it can report.

Each instance provides three non-blocking methods in addition to `configure` and `close`. The `write` method issues a command, `read` returns the available readings and `stop` ends the operation. Once the instance accepts a command, the script need not call another method to continue the operation.

> **Example**
>
> A [stepper motor](Actuator-Examples.md#21-a-dial-without-an-encoder) turns a dial. The motor takes 200 full steps per revolution and 16 microsteps per full step. The driver counts pulses. It has no shaft encoder or stall detector. The default stop mode is `"hold"`.
>
> ~~~js
> motor.setOrigin();                     // Assign zero to the current position.
> motor.rotate(Math.PI / 2, function(error) {
>     if (error)
>         return;
>     let count = this.read()?.stepPosition;
>     if (count !== undefined)
>         displayCount(count);           // 800 even if the dial jams.
> });
> ~~~

### 1.1 constructor

The [constructor](https://419.ecma-international.org/4.0/index.html#peripheral-class-pattern-constructor) takes one argument, an options object that specifies the hardware connections. For a single connection, `io` specifies the IO class constructor. The remaining connection properties are those of the IO type. For multiple connections, the actuator class specifies a property for each connection. See the [stepper motor](#241-properties-of-constructor-options-object).

The constructor resets the hardware it controls to a consistent initial state. It must not energize the actuator, even momentarily, or disturb other channels on a shared controller. If construction fails, the constructor releases all resources it allocated. The [formal algorithms](https://419.ecma-international.org/4.0/index.html#alg-peripheral-class-pattern) for the Peripheral Class Pattern describe how the instance acquires, configures and releases IO connections.

#### 1.1.1 Properties of constructor options object

| Property | Description |
|---|---|
| `limits` | An optional object that specifies [limits on operation](#121-limits-property). |
| `motion` | An optional object that specifies [motion settings](#122-motion-property), such as the rate or timeout for a move. |
| `defaultStop` | The default argument to [`stop`](#15-stop-method). The actuator class either supplies a default object or requires the script to supply one. |
| `onFault` | An optional callback function invoked on a [recoverable fault](#162-recoverable-faults). |
| `onError` | An optional callback function invoked on a [non-recoverable error](#163-non-recoverable-errors). |

### 1.2 configure method

The `configure` method is inherited from the Peripheral Class Pattern. The method takes one [options object](https://419.ecma-international.org/4.0/index.html#peripheral-class-pattern-configure-method). A call to `configure` must not start motion or energize an idle actuator.

If a change would affect an operation in progress or an output the actuator is maintaining, `configure` throws an `Error` with code `"state"`. During a move, this includes any change to the completion condition, stop mode or effort adjustment that applies to that move.

The constructor and `configure` accept `limits`, `motion` and `defaultStop`. The `configure` method changes only the options the script supplies. Only the constructor accepts IO connections, servo calibration, `onFault` and `onError`.

A new `defaultStop` replaces the entire default, including any effort adjustment. Once the actuator is holding its position, the script may change `defaultStop` for later operations. The current hold continues unchanged.

The constructor and `configure` ignore unrecognized top-level properties of the [options object](https://419.ecma-international.org/4.0/index.html#base-class-pattern-constructor). They validate the entire configuration before applying any changes. They retain the converted values, so later changes to the supplied objects have no effect.

If a property of `limits` or `motion` is unknown or unsupported, the constructor or `configure` throws an `Error` with code `"unsupported"`. This rule also applies to implementations that support no motion settings. A script can check [`configuration`](#17-configuration-property) before calling `configure`.

#### 1.2.1 limits property

The `limits` object has one property for each quantity the script limits. For example, `limits.effort` specifies the range of drive effort. Each property's value is an object with optional `min` and `max` properties. Both bounds are inclusive and use the [units](#141-units) of the quantity.

The `configure` method changes only the bounds the script supplies. For example, `motor.configure({limits: {effort: {max: 0.5}}})` changes the upper bound and leaves the lower bound unchanged. Setting a quantity to `null` removes both configured bounds, as in `motor.configure({limits: {effort: null}})`. Class and device limits still apply.

The implementation converts each bound to a [number](https://419.ecma-international.org/4.0/index.html#alg-ranges-numbers). A bound on a step coordinate must be an integer. The range for `effort` must include zero.

The constructor or `configure` throws a `TypeError` if the structure of `limits` is invalid. It throws a `RangeError` if a bound is not finite or is outside the range of the quantity.

If several limits apply to one quantity, the implementation compares them in the same units. The constructor or `configure` throws a `RangeError` if no value at the configured resolution satisfies all the limits.

| Property | Applies to |
|---|---|
| `effort` | The effort requested by `run` and the effort applied during operation, including regulation. The [stop mode](#151-values-of-the-mode-property) determines how to specify braking and holding effort. |
| `angularVelocity` | The signed rate requested by `rotateAt`. This limit does not set the speed of a positioning move. |
| `angle`, `stepPosition`, `position` | The destination of an absolute or relative move. |

If the requested value is outside the applicable limits, the method throws a [`RangeError`](#19-return-values-and-exceptions). During regulation, the applied effort must remain within the bounds even after conversion to the device resolution. A travel limit restricts the destination the script can request. It does not guarantee where the actuator will stop.

An implementation may support additional limits. It specifies the units of each limit and when it applies. It must enforce every limit it accepts.

> **Example**
>
> The script limits the drive effort of a DC motor to 80% in either direction.
>
> ~~~js
> motor.configure({limits: {effort: {min: -0.8, max: 0.8}}});
> motor.run(0.6);    // Request 60% of full drive.
> motor.run(1);      // RangeError. The request for 0.6 remains in effect.
> ~~~

#### 1.2.2 motion property

All motion settings are optional. An implementation may support any combination of them or none at all. The [`configuration.motion` property](#17-configuration-property) lists the supported settings. They apply equally to `write` and its equivalent methods.

| Property | Description |
|---|---|
| `stepRate` | The requested number of steps per second at the configured microstep setting. |
| `stepAcceleration` | The maximum change in stepping rate per second, in steps per second squared. The limit applies to both acceleration and deceleration. |
| `angularSpeed` | For a positional servo, the requested rate of change of the commanded angle in radians per second. |
| `angularAcceleration` | The maximum rate of change of the angular velocity commanded for a positional servo, in radians per second squared. |
| `timeout` | The time allowed for a move, in milliseconds. The interval begins when the instance accepts the command. |

For `Stepper`, `stepRate` and `stepAcceleration` apply to moves specified in steps or radians. For `PositionalServo`, `angularSpeed` and `angularAcceleration` apply to the sequence of angles sent to the servo. Neither the pulse rate nor the sequence of angles confirms the speed of the shaft.

The implementation determines the motion profile for each move, subject to the settings in effect and the limits of the device. The script need not send separate commands to accelerate and decelerate.

The destination or increment determines the direction. During the constant-speed portion of a move, the driver uses the requested rate within its specified resolution. On a short move, the driver may have to decelerate before it reaches that rate.

The `timeout` setting applies only to moves with a [completion condition](#161-completion-callback) the driver can detect. It applies even if the script omits the callback. The time allowed includes any required stop. If the move is still in progress when the deadline expires, the implementation reports a [timeout fault](#162-recoverable-faults). Neither `run` nor `rotateAt` has a completion deadline.

If no rate is set, the driver selects one. If neither the script nor the driver specifies a timeout, the move has no deadline.

The `configure` method changes only the properties the script supplies. A value of `null` restores the initial value of that property.

Each operation uses the settings in effect when the instance accepts the command. Changes during a move apply only to later commands. If the implementation cannot make the change without affecting the current move, [`configure`](#12-configure-method) throws an `Error` with code `"state"`.

An implementation may support additional `motion` properties. It specifies the units, initial values and ranges for its settings and enforces each setting it accepts.

The constructor or `configure` throws a `TypeError` if `motion` is not an object. The implementation converts each value except `null` to a number. Rates, accelerations and `timeout` must be positive. A value that is not finite or is outside the supported range causes a `RangeError`.

> **Example**
>
> The driver in the dial example supports both `stepRate` and `stepAcceleration`. The script halves the stepping rate for the second turn. The [acceleration example](Actuator-Examples.md#22-step-rate-and-acceleration) shows how the pulse rate changes during the first turn.
>
> ~~~js
> motor.configure({motion: {stepRate: 1600, stepAcceleration: 3200}});
> motor.rotateBy(2 * Math.PI, function(error) {  // Request one turn, or 3,200 steps.
>     if (error)
>         return reportResult(error);
>
>     this.configure({motion: {stepRate: 800}});  // Retain the acceleration limit.
>     this.rotateBy(2 * Math.PI, reportResult);   // Request a second turn.
> });
> ~~~
>
> The rate remains 800 steps per second until the script changes it.

### 1.3 write method

The `write` method issues one command. It returns `undefined` if the instance accepts the command and [throws an exception](#19-return-values-and-exceptions) if the instance rejects it.

The command object has exactly one enumerable own property. Its name selects the operation and its value specifies the requested quantity. If the command supports a [completion callback](#161-completion-callback), the script may pass it as the second argument.

An actuator class may provide a method equivalent to a call to `write`. The equivalent method has the same return value, exceptions and rules for completion callbacks as the corresponding call to `write`. For example, `motor.rotateBy(Math.PI)` and `motor.write({rotation: Math.PI})` both request a half turn.

Commands are not queued. When the instance accepts a command, the new command replaces the previous command or stop mode, including any output the actuator was maintaining. The implementation cancels pending output and ignores signals that apply only to the previous operation. A fault that persists may prevent the new operation from starting or cause it to fail.

The `rotate`, `stepTo` and `moveTo` methods specify absolute destinations. A method whose name ends in `By` specifies a change from the position when the instance accepts the command. If the move requires a reference, the implementation uses a measurement or a valid estimate of that position. It must not use the previous destination alone as the current position.

> **Example**
>
> An open-loop stepper motor starts at step 0.
>
> ~~~js
> motor.write({stepPosition: 1000}, reportResult);  // Request step 1,000.
> function advance() {
>     motor.stepBy(500, reportResult);  // Advance 500 steps from the current position.
> }
> ~~~
>
> If the instance accepts `stepBy(500)` at step 300, the new destination is step 800. The first callback receives an `Error` with code `"interrupted"`. The second callback receives `null` if the move succeeds.

#### 1.3.1 Feedback and control

In closed-loop operation, the device or implementation uses feedback to adjust the output to reach or maintain the requested value. In open-loop operation, it makes no such correction. The control algorithm and the interval between adjustments are implementation-dependent.

For example, a stepper motor controller can use an encoder to correct a position error without measuring speed or acceleration.

A method whose name ends in `At` specifies a rate. The device or implementation must use feedback to maintain that rate. The step pulse rate alone cannot confirm the shaft speed.

An actuator may use feedback for control, to detect completion or to provide a reading. These uses are independent. For example, a servo can maintain the requested angle without reporting it to the script. The script need not call `read`.

Some devices first obtain feedback after the operation starts. In that case, the implementation specifies when the feedback must be available.

| Condition | Result |
|---|---|
| Before accepting the command, the implementation knows it cannot obtain the required feedback. | The method [rejects the command](#19-return-values-and-exceptions) with an `Error` whose code is `"state"`. |
| After acceptance, the implementation detects that required feedback is missing or invalid when first needed or at any later time. | The implementation ends the affected operation and [reports a fault](#16-callbacks). The code is `"feedback"` unless the implementation detects the [underlying cause](#162-recoverable-faults). |
| Feedback used only for a reading becomes unavailable. | The operation continues. The `read` method omits the property. |

If required feedback is missing or invalid, the implementation must not switch to open-loop control, change the completion condition or use a stale reading.

> **Example**
>
> To maintain a speed of 5 radians per second with `motor.run(effort)`, the script periodically reads a speed sensor and adjusts the effort. With `motor.rotateAt(5)`, the controller adjusts the effort.

### 1.4 read method

The `read` method takes no arguments. It returns `undefined` if no readings are available. Otherwise, each call returns a new, mutable object containing only the available readings. See the [`sample` method](https://419.ecma-international.org/4.0/index.html#sensor-class-pattern-sample-method) of the Sensor Class Pattern.

If an IO operation fails during `read`, the method throws an `Error`. If the failure also prevents the actuator from controlling its output or completing the command, the implementation [reports the fault](#16-callbacks) as well.

| Property | Description |
|---|---|
| `commanded` | An optional copy of the last accepted command after conversion but before rounding to the device resolution. For a relative move, the value is the requested increment. |
| `effort` | The drive effort the device applies after regulation, limiting and ramping. This property is optional. The implementation omits it if the effort is unknown. |
| `angle`, `angularVelocity`, `position`, `stepPosition` | Measurements or estimates as specified by the actuator class. The requested value alone cannot serve as a reading. |

If the instance reports `commanded`, it omits the property until it accepts the first command. A rejected request leaves `commanded` unchanged. The property retains the request after a successful move, even when a stepper motor [stops automatically](#244-completion). The reported position may differ from the requested position.

The instance clears `commanded` when it accepts `stop` or when a fault ends the operation or the output the actuator was maintaining.

Changes to the returned object, including `commanded`, have no effect on the instance. The optional [`time` and `ticks` properties](https://419.ecma-international.org/4.0/index.html#provenance-sensor-class-pattern-identification-property-properties-of-sample-object) indicate when the implementation obtained the readings. A cached reading retains its original timestamp. The implementation omits a timestamp unless it applies to all the values returned.

> **Example**
>
> As a motor accelerates, `motor.read()` may return `{commanded: {effort: 0.8}, effort: 0.4}`. The script requested 80% of full drive. The controller is applying 40%. Neither value measures torque or speed.

#### 1.4.1 Units

The same units apply to method arguments, commands, limits and readings.

| Property | Quantity | Unit |
|---|---|---|
| `angle`, `rotation` | Angular position, angular displacement | Radian |
| `angularVelocity` | Angular velocity | Radian per second |
| `position`, `displacement` | Linear position, linear displacement | Meter |
| `stepPosition`, `steps` | Step coordinate, change in step coordinate | One increment at the configured step size |
| `effort`, `maxEffort` | Drive or braking effort, limit on holding effort | Fraction of full scale |

Step counts and coordinates are [integers](https://419.ecma-international.org/4.0/index.html#alg-ranges-numbers). A quantity with no specified unit is a fraction of full scale. If the implementation cannot express a reading in the specified unit, `read` omits it.

Positive rotation is clockwise when viewed from the end of the output shaft toward the actuator. For other arrangements, the implementation specifies the viewing direction. Where applicable, positive steps and positive drive correspond to increasing angle or position.

### 1.5 stop method

The `stop` method takes an optional object that specifies how to stop the actuator. It does not accept a completion callback.

When the instance accepts the request, it ends the current operation, cancels pending output and applies the selected mode. The method returns `undefined`. If the instance [rejects the request](#19-return-values-and-exceptions), the method throws an exception and the current operation continues.

The actuator may still be moving when `stop` returns. If the position is unknown, the script can select a supported mode that does not require a position reference.

The `defaultStop` option takes the same properties as the argument to `stop`, but requires `mode`. If `mode` is missing or `undefined`, the constructor or `configure` throws a `TypeError`. Both [validate the mode and any effort adjustment](#19-return-values-and-exceptions) without applying the mode or reusing values from a previous default. The instance must support the selected mode.

A call to `stop()` uses `defaultStop`. If the script omits `mode`, `stop` uses the default mode. If the script omits an effort adjustment, `stop` uses the default adjustment only for the default mode. An adjustment passed to `stop` applies only to that call.

If the actuator cannot apply the mode after accepting the request, the implementation [reports a fault](#16-callbacks).

#### 1.5.1 Values of the mode property

| Mode | Description |
|---|---|
| `"coast"` | Remove drive and let the motor turn freely without electrical braking. |
| `"brake"` | Oppose motion. |
| `"hold"` | Maintain the position the actuator occupies when the instance accepts the stop request. The device may measure, estimate or capture that position. |
| `"neutral"` | Apply the calibrated neutral signal. |
| `"release"` | Remove the control signal or disable the output that drives or holds the actuator. The effect on the mechanism depends on the device. |

For `"brake"`, the optional `effort` property specifies the braking effort. For `"hold"`, the optional `maxEffort` property limits the holding effort. Each property is valid only for its mode. The value must be greater than 0 and at most 1. If neither the script nor the default specifies an adjustment, the implementation selects the effort.

A device may support `"hold"` only if it can determine and maintain the position at the time of the request. For example, a positional servo that can only repeat the pulse width for the destination cannot hold an intermediate position. If the device supports `"hold"` but lacks a required position reference, `stop` throws an `Error` with code `"state"`.

Each class specifies its stop modes and whether [`close`](#18-close-method) is synchronous or asynchronous. A stepper motor supports `"hold"`, `"release"` or both. The script must select a supported default when it constructs the instance.

| Class | Required mode | Optional modes | Initial default | `close` |
|---|---|---|---|---|
| `PositionalServo` | `"release"` | `"hold"` | `"release"` | Asynchronous |
| `ContinuousServo` | `"neutral"` | `"release"` | `"neutral"` | Synchronous |
| `DCMotor` | `"coast"` | `"brake"`, `"hold"`, `"release"` | `"coast"` | Synchronous |
| `Stepper` | One of `"hold"` or `"release"` | Both may be supported | Supplied by the script | Asynchronous |

A DC motor supports `"release"` only if disabling the driver differs from selecting `"coast"`. Neither mode resumes a previous command.

> **Example**
>
> The fan coasts by default. The motor supports adjustable braking and the axis supports a limit on holding effort.
>
> ~~~js
> fan.stop();                                // Remove drive and allow the fan to coast.
> motor.stop({mode: "brake", effort: 0.5});  // Brake at half effort.
> axis.stop({mode: "hold", maxEffort: 0.25}); // Hold with at most 25% effort.
> ~~~

### 1.6 Callbacks

The script may supply [`onFault` and `onError`](https://419.ecma-international.org/4.0/index.html#base-class-pattern-callbacks) in the constructor options object. The implementation records the result and updates the instance before it [queues a task](https://419.ecma-international.org/4.0/index.html#alg-asynchronous-operations) to invoke a callback. It sets `this` to the instance for each callback.

The implementation delivers notifications in the order it determines the results, except as specified for [`close`](#18-close-method). An exception thrown by a callback must not prevent cleanup or later callbacks.

#### 1.6.1 Completion callback

`callback(error)`

A method that starts an operation with a completion condition the driver can detect is [asynchronous](https://419.ecma-international.org/4.0/index.html#base-pattern-async). Its optional last argument is a completion callback. Omitting the callback does not change how the operation runs.

If the operation has no completion condition or the driver cannot detect it, the method does not accept a completion callback. The implementation omits the command from `configuration.completion`. If the script supplies a function as the callback, the method throws an `Error` with code `"unsupported"`. A non-callable value other than `undefined` causes a `TypeError`. See [Return values and exceptions](#19-return-values-and-exceptions) for the order of argument checks.

The `run` and `rotateAt` methods have no completion condition. For commands that accept a completion callback, `configuration.completion` specifies one of the following values.

| Value | Completion condition |
|---|---|
| `"generated"` | The implementation has generated the last output in the sequence. |
| `"estimated"` | The model specified by the implementation indicates that the actuator has reached the destination. |
| `"measured"` | Feedback obtained after the operation started meets the condition for the current command. |

For `"measured"` completion, the implementation specifies what it measures and how it determines when the actuator reaches the destination. A device may signal arrival based on feedback for the current command. The implementation must not use a signal from a previous command to confirm arrival.

An implementation may require the measured value to stay within a specified tolerance for a specified interval. The interval begins with the first reading within tolerance for the current command. A reading that is invalid or outside the tolerance ends the interval.

An operation succeeds when it meets its completion condition and the actuator completes any action required by the class, such as [applying the default stop mode](#244-completion).

If the instance accepts a new command, `stop` or `close` before the operation finishes, the operation fails with an `Error` whose code is `"interrupted"`. A rejected request leaves the operation in progress.

The result is final as soon as the operation succeeds or fails, even if the callback has yet to run. The implementation invokes each supplied completion callback once, in command order, with `null` on success or the `Error` on failure.

#### 1.6.2 Recoverable faults

`onFault(error)`

A recoverable fault ends the affected operation or the output the actuator was maintaining. The instance remains usable. The implementation cancels pending output for that operation, responds as specified for the device and discards invalid readings and references. Clearing the fault must not restart the operation.

The implementation reports each recoverable fault once. The `code` property of the `Error` identifies the cause. If the implementation detects both a cause and its effects, it reports the cause. For example, if a stall causes the actuator to lose its position reference, the code is `"stall"`.

1. If the fault prevents completion and the script supplied a completion callback, the implementation passes the `Error` to that callback.
2. Otherwise, the implementation passes the `Error` to `onFault`, if supplied.

An interruption by the script does not invoke `onFault`.

For example, if the script supplies `onFault`, it receives recoverable faults during `rotateAt`. It also receives a fault if the actuator loses its hold after a move succeeds. The completion callback for that move still receives `null`.

| Value of `error.code` | Condition detected |
|---|---|
| `"feedback"` | Feedback required for control or completion is unavailable or no longer valid. |
| `"stall"` | The actuator has stalled. |
| `"limit"` | An unexpected travel limit has been reached. |
| `"timeout"` | The operation did not finish within the time allowed, starting when the instance accepted the command. |
| `"tracking"` | The difference between the required and observed values exceeded the allowed error throughout the specified interval. |
| `"reference"` | A required position reference has been lost. |
| `"output"` | The implementation could not apply the requested output or stop mode. |

The implementation specifies which faults it detects, how it distinguishes simultaneous causes and how it controls the outputs for each fault. It specifies the thresholds, intervals and deadlines it uses and any [`motion`](#122-motion-property) properties that adjust them. It may define additional error codes. A [non-recoverable error](#163-non-recoverable-errors) makes the instance unusable.

The implementation specifies when required feedback is valid, including how old a reading may be. It must not use invalid feedback to maintain an output or determine that an operation has completed.

Maximum drive effort alone does not indicate a stall or a tracking error. If the actuator never reaches the destination and the implementation detects no fault or timeout, the move can continue until the script interrupts it.

> **Example**
>
> A controller regulates shaft speed at 5 radians per second. It reports a [tracking fault](Actuator-Examples.md#14-speed-regulation-under-load) if the speed error exceeds 0.5 radians per second for 200 consecutive milliseconds. A speed of 4.4 radians per second for that interval causes a fault. If the speed reaches 4.5 radians per second before 200 milliseconds elapse, the error falls to exactly 0.5 radians per second and the interval ends without a fault.

#### 1.6.3 Non-recoverable errors

`onError()`

As in the [Sensor Class Pattern](https://419.ecma-international.org/4.0/index.html#sensor-class-pattern-callbacks), `onError` indicates that the instance can no longer be used. The script may call only `close`.

When the implementation detects a non-recoverable error, it rejects further operations, cancels pending output and attempts to disable the outputs. Any unfinished operation fails with an `Error` without a recoverable fault code. The implementation does not invoke `onFault` for this error.

The implementation delivers pending command results before invoking `onError`. It then closes the instance even if the script omitted `onError` or the callback threw an exception. A call to [`close`](#18-close-method) during this sequence shares the same close operation.

### 1.7 configuration property

The read-only [`configuration` property](https://419.ecma-international.org/4.0/index.html#provenance-sensor-class-pattern-configuration-property) returns an object that describes the current configuration. Changes to the object or its properties do not affect the instance.

| Property | Description |
|---|---|
| `control` | The [control method](#131-feedback-and-control) for each supported command, either `"openLoop"` or `"closedLoop"`. |
| `source` | The source of each [reading](#14-read-method), either `"measured"` or `"estimated"`, as described below. |
| `completion` | The [completion condition](#161-completion-callback) for each command that accepts a completion callback. |
| `limits` | The [limits](#121-limits-property) in effect, if any. |
| `defaultStop` | The default argument to [`stop`](#15-stop-method). |
| `stopModes` | An object with one own property for each supported [stop mode](#151-values-of-the-mode-property) and no others. Each value is an array of the adjustment names that mode accepts. |
| `motion` | The [motion settings](#122-motion-property) the script can change and their current values. |
| `calibration` | The pulse widths and corresponding angles or efforts used by a servo, if applicable. |

The own properties of `control` list all supported commands, including those for which the class specifies the control method. Each name is a command key used by `write`. For example, `control.rotation` describes `rotateBy`. A controller that regulates current without shaft feedback operates in open loop for an angle command.

A command can appear in `control` even when the instance cannot accept it. For example, a stepper motor lists `stepPosition` even when its origin is unknown. In that state, `stepTo` throws an `Error` with code `"state"`.

The `source` object has a property for each measurement or estimate the instance can report. It excludes `commanded` and `effort`. The implementation may omit a property if the class specifies its source.

A shaft encoder measures angle. A driver that calculates carriage travel from that angle reports an estimate of travel.

The `completion` object has one own property for each command that accepts a completion callback and no others. The implementation may omit `completion` or `source` if the corresponding object is empty.

The `stopModes` object includes the default mode. For example, `{coast: [], brake: ["effort"]}` describes a driver that supports coasting and adjustable braking.

The `motion` object has one own property for each supported setting, including any settings the implementation adds. A value of `null` means the setting is supported but has no numeric value. For example, `{stepRate: null}` indicates that the script can set the rate. If the driver does not support `stepRate`, it omits that property. An instance with no adjustable motion settings returns an empty `motion` object.

> **Example**
>
> A script can check for speed regulation, adjustable braking and a move timeout before starting the motor. A DC motor that supports only continuous operation has no move timeout.
>
> ~~~js
> let {control, stopModes, motion} = motor.configuration;
> let regulatesSpeed = Object.hasOwn(control, "angularVelocity");
> let adjustsBrake = stopModes.brake?.includes("effort") ?? false;
> let hasTimeout = Object.hasOwn(motion, "timeout");  // A supported setting may be unset.
> ~~~

The control method and completion condition for an operation are fixed when the instance accepts the command. The source of a reading may change only when the configuration changes. A change of source invalidates previous readings of that property. While the source is unavailable, `read` omits the property.

See [Feedback and completion](Actuator-Best-Practices.md#2-feedback-and-completion) for a comparison of two uses of shaft feedback.

### 1.8 close method

The `close` method cancels pending output and de-energizes the outputs the instance controls before releasing its IO connections. It does not apply `defaultStop`. It must not initiate motion or disturb other channels on a shared controller.

The [actuator class](#151-values-of-the-mode-property) determines whether `close` is synchronous or asynchronous. For `Stepper` and `PositionalServo`, `close` is asynchronous even if the device does not report arrival. For `DCMotor` and `ContinuousServo`, `close` is synchronous. In either case, the script may call `close()` without a callback.

Synchronous [`close`](https://419.ecma-international.org/4.0/index.html#alg-peripheral-class-pattern-prototype-close) cancels all pending callbacks, including fault and error notifications. The implementation [must not invoke a callback](https://419.ecma-international.org/4.0/index.html#base-class-pattern-close-method) after the script calls synchronous `close`.

An actuator class with asynchronous methods must provide [asynchronous `close`](https://419.ecma-international.org/4.0/index.html#alg-base-class-pattern-asynchronous-prototype-close). Its optional argument is a completion callback. If the argument is neither `undefined` nor callable, `close` throws a `TypeError` without changing the instance.

1. On the first call, the instance stops accepting operations, cancels pending output and deactivates the peripheral.
2. The implementation [interrupts any unfinished operation](#161-completion-callback) and delivers pending results and notifications, including `onError` when applicable.
3. The implementation releases the IO connections and clears the internal fields. When the instance is closed, it queues a task for each supplied close callback. Calls made while the instance is closing share the same operation and result.

The implementation attempts to release every connection even if it cannot deactivate the peripheral or release another connection. On failure, synchronous `close` throws an `Error`. Asynchronous `close` passes the `Error` to each supplied close callback in place of `null`.

Once the instance is closed, further calls to `close` have no effect on the hardware. For each later call to asynchronous `close` with a callback, the implementation queues a task to invoke the callback with `null`.

See [Releasing an actuator](Actuator-Best-Practices.md#7-releasing-an-actuator) for the effects of removing holding effort.

> **Example**
>
> The DC motor `motor` closes synchronously. The stepper motor `dial` closes asynchronously.
>
> ~~~js
> motor.close();             // The motor's IO connections are released on return.
>
> dial.stepBy(800, function(error) {
>     reportResult(error);   // The move result is delivered first.
> });
> dial.close(function(error) {
>     reportResult(error);   // The close result is delivered after cleanup.
> });
> ~~~
>
> If the move is unfinished when `close` is called, the first callback receives an `Error` with code `"interrupted"`. A successful close passes `null` to the second callback.

### 1.9 Return values and exceptions

The `write` method, its equivalent methods and `stop` return `undefined` when the instance accepts the request. If the instance rejects the request, the method throws an exception without registering a callback. The rejection itself does not change the operation, output or readings. The [callback and fault handling rules](#16-callbacks) apply to failures detected after the instance accepts the request.

All instance methods except `close` first check the receiver using [CheckInternalFields](https://419.ecma-international.org/4.0/index.html#alg-internal-fields-checkinternalfields). The `configuration` getter performs the same check. If the instance is [closed](https://419.ecma-international.org/4.0/index.html#base-class-pattern-close-method), the method or getter throws an `Error`. If the instance is closing or has encountered a non-recoverable error, it throws an `Error` with code `"state"`.

An unknown command key or limit name causes an `Error` with code `"unsupported"`. For example, `write({spin: 1})` throws this error on a motor without a `spin` command. The `mode` property takes one of the values in the [stop mode table](#151-values-of-the-mode-property). An unknown mode such as `"spin"` causes a `RangeError`. A valid mode that the instance does not support causes an `Error` with code `"unsupported"`.

The constructor and `configure` ignore unrecognized top-level options. The `write` and `stop` methods reject extra enumerable own properties. For example, ignoring a misspelled `mode` property could cause `stop` to apply the default mode.

The `write` and `stop` methods check their arguments in the following order. A method equivalent to `write` uses the corresponding command key and argument. An error code is the value of the `code` property of the `Error`.

1. The method treats an optional argument with the value `undefined` as absent. If a supplied callback is not callable, the method throws a `TypeError`.
2. The argument to `write` must be an object with exactly one enumerable own property. Its key must be a string. The optional argument to `stop` must be a non-callable object. Its only permitted enumerable own properties are `mode`, `effort` and `maxEffort`. An invalid structure causes a `TypeError`.
3. The method considers only these enumerable own properties. It reads each recognized value once. It treats an optional `stop` property with the value `undefined` as absent. It converts `mode` to a [string](https://419.ecma-international.org/4.0/index.html#alg-ranges-strings) and each quantity to a [number](https://419.ecma-international.org/4.0/index.html#alg-ranges-numbers).
4. The method supplies any [default values for `stop`](#15-stop-method). It throws a `RangeError` for a non-finite number or a value outside the range specified by its type or class. An unknown mode or an adjustment invalid for that mode also causes a `RangeError`.
5. An unknown command key or an unsupported operation, mode or adjustment causes an `Error` with code `"unsupported"`. The method throws the same error if the script supplies a callback for an operation that does not accept one.
6. The method throws an `Error` with code `"state"` if a fault, a missing reference or [unavailable feedback](#131-feedback-and-control) prevents the operation. The `write` method and its equivalents also throw this error if the instance cannot replace the current operation.
7. For a move, the implementation determines the destination when it accepts the command. The method throws a `RangeError` if the request violates a limit or if a step count or coordinate is outside the integer range.

An argument check may run script, for example when the method reads a property with a getter. If the script throws an exception, the method propagates it. If the script returns after changing the operation, configuration, origin or status of the instance, the method throws an `Error` with code `"state"` before proceeding. This rule also applies to `configure` and `setOrigin`. Rejecting the request does not undo changes the script made.

> **Example**
>
> For `"coast"`, specifying `effort` causes a `RangeError`. For a brake with fixed effort, it causes an `Error` with code `"unsupported"`. Requesting `"hold"` without a required position reference causes an `Error` with code `"state"`.

### 1.10 Host Provider Class Pattern

The host provider instance should make its actuator constructors available through the `actuator` property, following the convention for [sensors](https://419.ecma-international.org/4.0/index.html#host-provider-instance-sensors) and [displays](https://419.ecma-international.org/4.0/index.html#host-provider-instance-displays).

## 2 Actuator Classes

This section defines four Actuator Classes that conform to the Actuator Class Pattern. A class may use a dedicated controller in place of individual IO connections. The implementation specifies how to connect the controller, any additional IO connections and any device-specific options.

For a direct [Digital](https://419.ecma-international.org/4.0/index.html#io-classes-digital-properties-of-constructor-options-object) connection, 0 means inactive and 1 means active. The `activeLow` option selects the physical level for each signal independently. The implementation must set the drive outputs to their inactive state before enabling the device.

For `ContinuousServo` and `DCMotor`, `run(effort)` is equivalent to `write({effort})`. The optional `effort` reading uses the same scale as the argument to `run`. It may also be available during speed regulation. The `read` method omits `effort` before the actuator applies drive and while a mode selected by `stop` is in effect.

The call `run(0)` is a drive command. It selects neutral on a continuous rotation servo and coasting on a DC motor, regardless of `defaultStop`. While the drive decreases, `effort` reports the drive actually applied. Once it reaches zero, an instance that reports both properties returns `{commanded: {effort: 0}, effort: 0}`. After the instance accepts `stop()`, `read` omits both properties.

For a direct connection to either servo class, the constructor takes the [PWM constructor options](https://419.ecma-international.org/4.0/index.html#io-classes-pulse-width-modulation-properties-of-constructor-options-object), including `io`, `pin` and the optional frequency `hz`. For example, a frequency of 50 Hz gives a period of 20 milliseconds. If the servo requires several connections, `pwm` specifies the PWM connection. The driver specifies the other connections.

The script may supply a complete `calibration` object at construction. Otherwise, the implementation uses its calibration for the device. If the implementation has no calibration for the device, the script must supply one. The [`configuration` property](#17-configuration-property) reports the calibration in use.

Pulse widths are in microseconds. The implementation uses the actual PWM frequency and resolution to convert pulse widths to duty cycles.

The constructor throws a `TypeError` if a required calibration or property is missing or if the structure is invalid. If the controller cannot accept a supplied calibration, the constructor throws an `Error` with code `"unsupported"`.

Before enabling output, the constructor converts the calibration values to numbers. Each pulse width must be greater than zero and less than one period, both before and after conversion to the available PWM resolution. The pulse widths must remain distinct after conversion. The constructor throws a `RangeError` for a non-finite value, an invalid range or a pulse width that fails either check.

### 2.1 Positional servo

The `PositionalServo` class implements access to a servo whose shaft angle is set by pulse width. The initial default stop mode is `"release"`.

The call `rotate(angle)` is equivalent to `write({angle})`. The angle is relative to the calibrated zero and must be within the calibrated range.

The `calibration` object specifies `minAngle` and `maxAngle` in radians. The value of `minAngle` must be less than `maxAngle`. The properties `pulseAtMin` and `pulseAtMax` specify the corresponding pulse widths. Either width may be larger. For a supplied calibration, the implementation interpolates linearly between the endpoints, including at zero if the range contains zero.

If `motion` specifies `angularSpeed` or `angularAcceleration`, the driver changes the commanded angle over time. It starts from a measurement, a valid estimate or the last angle sent to the servo. If the move requires a starting angle and none is available, the driver rejects the move with code `"state"`. The last angle sent to the servo can serve as the starting angle even when the shaft position is unknown.

> **Example**
>
> The driver knows the starting angle is zero. The script requests a half turn at π/2 radians per second and limits acceleration to π radians per second squared.
>
> ~~~js
> servo.configure({motion: {angularSpeed: Math.PI / 2, angularAcceleration: Math.PI}});
> servo.rotate(Math.PI);  // Move to the opposite end of this servo's range.
> ~~~

The servo uses feedback internally to control the shaft angle. The optional `angle` reading gives the measured or estimated shaft angle. If the driver knows only the pulse width, `read` may return `{commanded: {angle: a}}` after `rotate(a)`. It must omit the top-level `angle` property.

The [completion condition](#161-completion-callback) may be `"estimated"` using a model of travel time or `"measured"` using shaft feedback. If neither is available, `rotate` does not accept a completion callback. The servo may maintain the requested angle after the move ends.

See the [positional servo example](Actuator-Examples.md#11-positional-servo) for the relation between pulse width, commanded angle and shaft position.

### 2.2 Continuous rotation servo

The `ContinuousServo` class implements access to a continuous rotation servo. The argument to `run` ranges from −1 to 1. A value of −1 selects reverse, 0 selects neutral and 1 selects forward. The implementation interpolates between neutral and the corresponding endpoint for intermediate values. The initial default stop mode is `"neutral"`.

The `calibration` object specifies `pulseAtMin`, `pulseAtNeutral` and `pulseAtMax` for efforts of −1, 0 and 1. The neutral pulse width must lie strictly between the other two widths. Otherwise, the constructor throws a `RangeError`.

> **Example**
>
> A [continuous rotation servo](Actuator-Examples.md#12-continuous-rotation-servo) has pulse widths of 1,500 microseconds at neutral and 2,000 microseconds at full forward drive.
>
> ~~~js
> function setDrive(pressed) {
>     if (pressed)
>         wheel.run(0.5);   // Apply a pulse width of 1,750 microseconds.
>     else
>         wheel.stop();     // Return to neutral.
> }
> ~~~

### 2.3 DC motor

The `DCMotor` class implements access to a bidirectional DC motor. The argument to `run` ranges from −1 to 1. Its sign specifies direction. A value of 0 removes drive and allows the motor to coast. The initial default stop mode is `"coast"`.

For a driver with a PWM input and a direction input, the constructor takes `pwm` and `direction` connections. For separate forward and reverse PWM inputs, it takes `forward` and `reverse` connections. The optional `enable` connection controls the output stage. The optional `encoder` connection supplies shaft feedback. Each connection is an IO options object. A single controller connection follows the [Peripheral Class Pattern](#11-constructor).

The implementation specifies which connections the driver requires. The constructor throws a `TypeError` if a required connection is missing or if the script mixes the two direct connection arrangements. A logical 1 on `direction` selects positive drive. The driver determines the output sequence for coasting, braking and reversing direction. A driver must support coasting to implement `DCMotor`.

An implementation that uses feedback to regulate shaft velocity may provide `rotateAt(angularVelocity)`, equivalent to `write({angularVelocity})`. A value of 0 requests regulation at zero radians per second. When the instance accepts `run`, speed regulation ends. The optional `angularVelocity` reading gives the measured or estimated shaft velocity in radians per second.

> **Example**
>
> The [motor controller](Actuator-Examples.md#14-speed-regulation-under-load) uses an encoder to regulate shaft velocity.
>
> ~~~js
> motor.rotateAt(5);      // Maintain 5 radians per second.
> function coast() {
>     motor.run(0);       // End regulation and remove drive.
> }
> ~~~
>
> With `motor.rotateAt(0)`, the controller would continue to regulate speed and could apply drive to keep the shaft stationary.

### 2.4 Stepper motor

The `Stepper` class implements access to a motor with step and direction inputs. One step is one increment at the configured microstep setting. The implementation generates and times the step pulses. The script need not issue pulses or call a method repeatedly to advance the motor.

An implementation may use a timer and Digital IO, a hardware pulse generator or a separate controller. It may send pulses to a controller in advance only if it can still count and cancel pulses and report completion as specified below.

#### 2.4.1 Properties of constructor options object

| Property | Description |
|---|---|
| `step` | The IO connection for the step signal. This property is required. |
| `direction` | The IO connection for the direction signal. This property is required. |
| `enable` | The IO connection for the enable signal, if required by the driver. |
| `stepsPerRevolution` | The number of full steps per revolution. It must be a positive integer. Angular commands and conversion of step counts to radians require this property. |
| `microsteps` | The number of increments per full step. It must be a positive integer. The default is 1. |
| `defaultStop` | An object specifying a [stop mode](#151-values-of-the-mode-property) of `"hold"` or `"release"`. This property is required. |

An implementation may provide connections for an encoder or a stall detector. A [driver peripheral](Actuator-Examples.md#33-stepper-motor-with-a-driver-peripheral) may provide these functions.

With Digital outputs, the step signal is inactive between pulses. The active edge is the transition from logical 0 to logical 1. By default, this is a rising edge. Setting `activeLow: true` on `step` selects a falling edge. The Digital `edge` option applies only to input notifications.

A logical 1 on `direction` selects a positive step. A logical 1 on `enable` enables drive. Setting `activeLow: true` on either connection reverses the physical levels for that signal. In the [dial example](Actuator-Examples.md#21-a-dial-without-an-encoder), a logical 0 on `enable` sets the pin high and disables drive.

The implementation observes the driver's minimum pulse widths, enable delay and direction setup and hold times. If it cannot generate the requested rate within those limits, it throws a `RangeError`.

#### 2.4.2 setOrigin method

The origin is initially unknown. The `setOrigin` method assigns a step coordinate to the current shaft position without moving the shaft. Its optional argument defaults to 0. The method returns `undefined`.

The `setOrigin` method converts its argument to a number. It throws a `RangeError` unless the result is an integer in the [specified range](https://419.ecma-international.org/4.0/index.html#alg-ranges-numbers). A call during a move throws an `Error` with code `"state"`.

Later commands and readings use the new origin. The implementation discards cached readings that used the previous origin. Calling `setOrigin` does not locate a reference mark, change the numerical travel limits or clear a fault.

#### 2.4.3 Properties of the command object

| Property | Equivalent method | Description |
|---|---|---|
| `stepPosition` | `stepTo(n)` | Move to step coordinate `n`. |
| `steps` | `stepBy(n)` | Move by `n` steps. |
| `angle` | `rotate(a)` | Move to angle `a` relative to zero. |
| `rotation` | `rotateBy(a)` | Rotate by `a` radians. |

The `stepTo` and `rotate` methods require a known origin. The `stepBy` and `rotateBy` methods may operate without an origin only if the implementation can make the relative move and check all applicable limits. If a required coordinate is unknown, the method throws an `Error` with code `"state"`. Angles may span multiple revolutions.

> **Example**
>
> The motor in the dial example starts at step 800, one quarter turn from the origin. The argument to `turn` selects a relative or an absolute move.
>
> ~~~js
> function turn(relative) {
>     if (relative)
>         motor.rotateBy(Math.PI);  // Add 1,600 steps to reach step 2,400.
>     else
>         motor.rotate(Math.PI);    // Move to step 1,600.
> }
> ~~~

To convert an angle to steps, the implementation multiplies the angle in radians by `stepsPerRevolution` and `microsteps` and divides by 2π. It rounds to the nearest integer, with ties away from zero. For `rotate`, it rounds the destination. For `rotateBy`, it rounds the increment before adding it to the starting position.

If `stepsPerRevolution` is absent, an angular command or an angular travel limit causes an `Error` with code `"unsupported"`.

For an absolute move in open loop, the implementation subtracts the current [step coordinate](#245-properties-of-the-object-returned-by-read) from the destination to obtain the signed step count. For a relative move, it uses the signed increment directly.

For a closed-loop move, the destination specifies the shaft position. For a relative move, the implementation uses the shaft position when it accepts the command or measures the change in shaft position directly. The pulse count alone cannot determine the shaft position.

The destination must satisfy every travel limit both before and after rounding, whether the script specifies steps or radians. For a relative move, the implementation adds the increment to the starting position. It compares destinations and limits in the same units without rounding the limits outwards.

> **Example**
>
> An upper limit on `angle` corresponds to 9.8 steps. A request for an angle corresponding to 9.6 steps rounds to 10 and exceeds the limit. With a limit of 10 steps, a request for an angle corresponding to 10.2 steps exceeds the limit before rounding. Both calls throw a `RangeError`.

The implementation counts each pulse once, at its active edge. If the instance accepts a replacement move during a pulse, the replacement takes effect when that pulse ends. To check the new destination, the implementation includes that pulse and excludes all later pulses scheduled for the previous move.

If the implementation cannot determine the position at the end of that pulse or cancel the remaining pulses, it rejects the new move with code `"state"`. When it accepts the move, it cancels the remaining pulses and observes the direction setup and hold times. Neither `stop` nor `close` requires a new destination.

#### 2.4.4 Completion

For open-loop positioning, the completion condition is `"generated"`. The sequence ends when the last step pulse ends, even if the controller accepted the entire sequence earlier. An encoder used only to report position does not change this condition.

For closed-loop positioning, the controller uses feedback to detect arrival at the destination after conversion to whole steps. If the driver can detect arrival from the feedback or a signal from the controller, the completion condition is [`"measured"`](#161-completion-callback).

If only the device can detect arrival, the device must apply the default stop mode on arrival. If it cannot do so, the command is unsupported. Otherwise, the implementation omits the command from `configuration.completion` and rejects a supplied [completion callback](#161-completion-callback). It must not substitute `"generated"` completion.

> **Example**
>
> The axis uses shaft feedback. Its controller requires the shaft to stay within half a step of the destination for 50 milliseconds. The script sets a two-second timeout.
>
> ~~~js
> axis.configure({motion: {timeout: 2000}});  // Allow two seconds for each move.
> axis.stepTo(800, reportResult);             // Move to step 800.
> ~~~
>
> The two seconds include the time to apply the [final hold](Actuator-Examples.md#23-measured-arrival).

For a move of zero steps, an open-loop sequence ends without a pulse. A closed-loop move still requires confirmation of arrival for that command. The implementation always invokes a supplied completion callback asynchronously.

When the open-loop sequence ends or the closed-loop actuator reaches its destination, the actuator applies `defaultStop`, including any limit on holding effort. This rule also applies to a move of zero steps. The move succeeds only after the actuator applies the mode. If it cannot apply the mode, the move fails.

If the actuator loses its hold after the move succeeds, the implementation reports a separate [fault](#162-recoverable-faults). After `"release"`, the script can check the [position reference](#245-properties-of-the-object-returned-by-read) before using the previous origin.

#### 2.4.5 Properties of the object returned by read

| Property | Description |
|---|---|
| `stepPosition` | The coordinate assigned by `setOrigin` plus the signed count of increments issued since that call. |
| `angle` | Shaft angle in radians relative to the same zero, including complete revolutions. |

While the origin is known, `read` returns `stepPosition`. The count includes any corrective steps. As an estimate of shaft position, `stepPosition` has source `"estimated"`.

To estimate `angle`, the instance multiplies `stepPosition` by 2π and divides by the product of `stepsPerRevolution` and `microsteps`. If `stepsPerRevolution` is absent, `read` omits the estimate.

A measured `angle` gives the shaft angle relative to the same zero, including complete revolutions. If feedback cannot determine that angle, `read` omits it. The implementation must not substitute a pulse count for a measurement.

A temporary difference between the count and the shaft position does not by itself indicate a loss of synchronization.

Releasing the motor immediately invalidates the origin unless the implementation can still verify shaft position relative to that origin. If the shaft moves independently and the step count no longer represents its position, the origin becomes unknown. The previous destination and the absence of new pulses do not verify the position.

A change in step size, a detected reset, a loss of synchronization or unaccounted motion also invalidates the origin. While the origin is unknown, `read` omits both `stepPosition` and `angle`. A call to `stepTo` or `rotate` then fails with code `"state"`.

A move fails if it loses a required reference. A detected reset or loss of synchronization causes a move to fail even if the move began without an origin.

## 3 Additional examples (informative)

### 3.1 Linear actuator

A [linear actuator](Actuator-Examples.md#31-linear-actuator) moves to an extension of 25 mm and then extends another 20 mm. A [pneumatic cylinder](Actuator-Examples.md#34-pneumatic-cylinder) uses the same commands with position feedback.

### 3.2 Heater

A [heater](Actuator-Examples.md#32-heater) accepts a duty cycle. A [temperature controller](Actuator-Examples.md#35-temperature-controller) accepts a target temperature and varies the duty cycle to maintain it.

### 3.3 Stepper motor with a driver peripheral

A [stepper motor and a driver peripheral](Actuator-Examples.md#33-stepper-motor-with-a-driver-peripheral) use a stall signal and a reference switch to locate the origin.
