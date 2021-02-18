This specification provides a protocol for realtime lap information, intended to be published to individual pilot's OSD through VRx Control.

## Current specification (0.5; under active development)

### `race` Race Data Object

The race data object contains information about the race that is important to the interpretation of other data.

* `win_condition` (int): Win condition of the active race format, as enumerated in [RHRace.WinCondition](https://github.com/RotorHazard/RotorHazard/blob/master/src/server/RHRace.py)

### `current` Current Lap Data Object

The current lap data object contains data of the pilot currently crossing.

* `seat` (int): seat number (1-16) for pilot that holds this position
* `position` (null|int): rank (1-16) in current race; null if undetermined
* `callsign` (str): callsign as entered in RotorHazard database
* `lap_number` (null|int): current lap count; null at race start, 0 for hole shot time
* `last_lap_time` (int): time of most recently completed lap in milliseconds; or time of hole shot if lap=0
* `total_time` (int): race clock in milliseconds at time of most recently completed crossing
* `total_time_laps` (int): total time in milliseconds of counted laps (excludes hole shot time)
* `consecutives` (null|int): total time in milliseconds of best 3 consecutive laps together
* `is_best_lap` (boolean): true if this lap is pilot's personal best during this race, false otherwise or for hole shot

### `next_rank` Next Rank Split Data Object

The next rank split data object contains information about the pilot that occupies the next higher rank at the time of crossing.

* `seat` (int): seat number (1-16) for pilot that holds this position
* `position` (null|int): rank (1-16) in current race; null if undetermined
* `callsign` (str): callsign as entered in RotorHazard database
* `split_time` (int): time difference in milliseconds from current crossing pilot
* `lap_number` (null|int): current lap count; null at race start, 0 for hole shot time
* `last_lap_time` (null|int): time in milliseconds of most recently completed lap; time of hole shot if lap=0; null at race start
* `total_time` (int): race clock in milliseconds at time of most recently completed crossing

### `first_rank` First Rank Split Data Object

The first rank split data object contains information about the pilot that occupies the highest rank (1) at the time of crossing.

* `seat` (int): seat number (1-16) for pilot that holds this position
* `position` (null|int): rank (1-16) in current race; null if undetermined
* `callsign` (str): callsign as entered in RotorHazard database
* `split_time` (int): formatted time difference* from current crossing pilot
* `lap_number` (null|int): current lap count; null at race start, 0 for hole shot time
* `last_lap_time` (null|int): time in milliseconds of most recently completed lap; time of hole shot if lap=0; null at race start
* `total_time` (int): race clock in milliseconds at time of most recently completed crossing

## Usage Notes

* The next lap split and first lap split objects may not be delivered (object is null) if they are invalid; for example, pilot occupies highest rank
* Splits against the next rank SHOULD be prepended with a positive sign: "+1:23.456"
* Splits against the following pilot become available when that pilot crosses. Should this information be desired, implementers must read all crossing events to determine when a matching result is received in the Next Rank Split data object. The following pilot's split is the `split_time` in the Next Rank Split data object.
* Splits against the following rank SHOULD be prepended with a negative sign: "-1:23.456"
* Win conditions often change what information is most important to pilots. Implementers should consider revising the display based on this value.
