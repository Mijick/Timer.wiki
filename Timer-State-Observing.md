## Timer State Observing

### Overview
The library offers various ways to monitor updates to the timer state. You can use closures, binding, or subscribe to publisher updates.

### Available Properties
- `@Published var timerTime: MTime`
  - Timer time publisher
  - By default, updates are triggered each time the timer status is marked as `finished`. The frequency for updating this property can be configured with function `publish`. See more here [Timer Set-Up](Timer-Set-Up)

- `@Published public var timerStatus: MTimerStatus`
  - Timer status publisher
  - Available states: `notStarted`, `inProgress`, `cancelled`, `paused`, `finished`
  - Value updates: 
     - if timer is over
     - on using control methods. See all methods here [Timer State Control](Timer-State-Control)
 
-  `@Published public private(set) var timerProgress`
   - Timer progress publisher 
   - By default, updates are triggered each time the timer status is marked as `finished`. The frequency for updating this property can be configured with function `publish`. See more here [Timer Set-Up](Timer-Set-Up)


### Available Methods


