This specification provides a protocol for realtime lap information, intended to be published to individual pilot's OSD through VRx Control.

## Current specification (0.7; under active development)

### `race` Race Data Object

The race data object contains information about the race that may be important to the interpretation of other data.

* `total_pilots` (int): total number of pilots in the race
* `lap_max` (null|int): lap count cap (for fixed-lap-count races)
* `consecutives_base` (int): maximum number of laps from which the `consecutives` value may be determined
* `win_condition` (int): win condition of the active race format, as enumerated in [RHRace.WinCondition](https://github.com/RotorHazard/RotorHazard/blob/master/src/server/RHRace.py)
* `best_lap` (int): total time in milliseconds of best race (or course) lap
* `best_lap_callsign` (str): callsign of pilot holding `best_lap` record
* `split_count` (int): number of split timers configured for this race

### `current` Current Lap Data Object

The current lap data object contains data of the pilot currently crossing.

* `callsign` (str): callsign as entered in RotorHazard database
* `seat` (int): seat number (1-16) for pilot that holds this position
* `position` (null|int): rank (1-16) in current race; null if undetermined
* `lap_number` (null|int): current lap count; null at race start, 0 for hole shot time
* `split_number` (int): current split timer identifier (0 for start/finish) 
* `time` (int): time of most recently completed lap in milliseconds; or time of hole shot if lap=0
* `total_time` (int): race clock in milliseconds at time of most recently completed crossing
* `total_time_laps` (int): total time in milliseconds of counted laps (excludes hole shot time)
* `consecutives` (null|int): total time in milliseconds of best N consecutive laps together
* `consecutives_base` (int): number of laps from which the `consecutives` value is determined
* `is_best` (boolean): true if this lap is pilot's personal best during this race, false otherwise or for hole shot

### `next_rank` Next Rank Data Object

The next rank data object contains information about the pilot that occupies the next higher rank at the time of crossing.

* `callsign` (str): callsign as entered in RotorHazard database
* `seat` (int): seat number (1-16) for pilot that holds this position
* `position` (null|int): rank (1-16) in current race; null if undetermined
* `diff_time` (int): time difference in milliseconds from current crossing pilot
* `lap_number` (null|int): current lap count; null at race start, 0 for hole shot time
* `split_number` (int): current split timer identifier (0 for start/finish) 
* `last_time` (null|int): time in milliseconds of most recently completed lap or split; time of hole shot if lap=0; null at race start
* `total_time` (int): race clock in milliseconds at time of most recently completed crossing

### `first_rank` First Rank Data Object

The first rank data object contains information about the pilot that occupies the highest rank (1) at the time of crossing.

* `callsign` (str): callsign as entered in RotorHazard database
* `seat` (int): seat number (1-16) for pilot that holds this position
* `position` (null|int): rank (1-16) in current race; null if undetermined
* `diff_time` (int): formatted time difference* from current crossing pilot
* `lap_number` (null|int): current lap count; null at race start, 0 for hole shot time
* `split_number` (int): current split timer identifier (0 for start/finish) 
* `last_time` (null|int): time in milliseconds of most recently completed lap or split; time of hole shot if lap=0; null at race start
* `total_time` (int): race clock in milliseconds at time of most recently completed crossing

## Usage Notes

* The next rank and first rank objects may not be delivered (object is null) if they are invalid; for example, pilot occupies lowest or highest rank
* Differences against the next rank SHOULD be prepended with a positive sign: "+1:23.456"
* Differences against the following pilot become available when that pilot crosses. Should this information be desired, implementers must read all crossing events to determine when a matching result is received in the Next Rank data object. The following pilot's difference is the `diff_time` in the Next Rank  data object.
* Differences against the following rank SHOULD be prepended with a negative sign: "-1:23.456"
* The result's `consecutives_base` MAY be displayed alongside the `consecutives` value if it matches the race's `consecutives_base`: "3/1:23.456"
* The result's `consecutives_base` SHOULD be displayed alongside the `consecutives` value if it is lower than the race's `consecutives_base`: "2/1:23.456"
* Win conditions often change what information is important to pilots. Implementers should consider revising the display based on this value.
