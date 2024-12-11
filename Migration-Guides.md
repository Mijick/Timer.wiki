> **Widziałam już koty bez uśmiechu – pomyślała Alicja – ale uśmiech bez kota widzę po raz pierwszy w życiu. To doprawdy nadzwyczajne!**

## Migration Guides

### 1.x.x -> 2.0.0
**Overall**: 
  - We decided to change the way we work with timers. Each new instance of the timer must be registered.
  - The `MijickTimer` now allows you to observe state changes in very different ways. Just choose which one you prefer more. 

#### Updates of old features 
- There are no more static methods to control the state of the timer. It is necessary to create an object and only then call set-up and state control methods. 
- The initialization of the new `MTimer` object has been changed: `MTimer.createNewInstance()` -> `MTimer(MTimerID(rawValue: "Your_Custom_ID"))`
- Method `stop()` renamed to `cancel()`

#### New Features
- Added new control method `skip()` that allows to skip timer to it's final state.
- It is no longer necessary to call the `publish()` function to make the timer work. All you need to do is initialize `MTimer` and call `start()`. The state will be updated when the timer expires. 
- The status of the timer is expanded. Available statuses: `notStarted`, `running`, `finished`, `paused`.
- `MTimer` has become an `ObservableObject`. This means that you can observe updates to its `Published` values: `timerTime`, `timerStatus`, `timerProgress`.
- Added visionOS support.

