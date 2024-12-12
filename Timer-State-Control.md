> **Problem w tym - powiedział Hampty Dampty - kto kim rządzi. To wszystko.**

## Timer State Control

### Overview
There are various methods available for managing the timer's state, including starting, pausing, and even resetting it.

### Available Methods
 - `start` methods. 
   - To get more information about how to start the timer see [Timer Start-Up](Timer-Start-Up) page. 

***

- `func cancel()`
  - Stop the timer
  - Resets its current time to the initial value.
``` swift
MTimer(.id).cancel()
```
The command shifts the timer publishers into the following state.
> timerTime = start time <br>
> timerStatus = .notStarted <br>
> timerProgress = 0

***

- `func pause()`
  - Pause the timer.
``` swift
MTimer(.id).pause()
```
The command shifts the timer publishers into the following state.
> timerTime = current time <br>
> timerStatus = .paused <br>
> timerProgress = current progress

***

- `func resume() throws`
  - Resume the paused timer.
``` swift
try MTimer(.id).resume()
```
The command shifts the timer publishers into the following state.
> timerTime = current time <br>
> timerStatus = .running <br>
> timerProgress = current progress

***

- `func skip() throws`
  - Stop the timer
  - Updates timer status to the final state
``` swift
try MTimer(.id).skip()
```

The command shifts the timer publishers into the following state.
> timerTime = end time <br>
> timerStatus = .finished <br>
> timerProgress = 1.0

***

- `func reset()`
  - Stop the timer
  - Resets all timer states to default
``` swift 
MTimer(.id).reset()
```

The command shifts the timer publishers into the following state.
> timerTime = 0 <br>
> timerStatus = .notStarted <br>
> timerProgress = 0


## See also
- [Timer Initialising](Timer-Initialising)
- [Timer Set-Up](Timer-Set-Up)
- [Timer Start-Up](Timer-Start-Up)
- [Timer State Observing](Timer-State-Observing)