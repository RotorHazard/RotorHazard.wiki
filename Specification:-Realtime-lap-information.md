This specification provides a protocol for realtime lap information, intended to be published to individual pilot's OSD through VRx Control.

## Current specification (0.2; under active development)

### `race` Race Data Object

The race data object contains information about the race that is important to the interpretation of other data.

* `win_condition` (int): Win condition of the active race format, as enumerated in [RHRace.WinCondition](https://github.com/RotorHazard/RotorHazard/blob/master/src/server/RHRace.py)

### `current` Current Lap Data Object

The current lap data object contains data of the pilot currently crossing.

* `position` (str): rank in current race (1-8); "-" if undetermined
* `callsign` (str): callsign as entered in RotorHazard database
* `lap_number` (str): current lap count; empty at race start, "HS"* for hole shot time
* `last_lap_time` (str): formatted time* of most recently completed lap; or time of hole shot if lap=0
* `total_time` (str): formatted race clock* at time of most recently completed crossing
* `total_time_laps` (str): formatted total time* of counted laps (excludes hole shot time)
* `consecutives` (str): formatted total time* of best 3 consecutive laps together
* `is_best_lap` (boolean): true if this lap is pilot's personal best during this race, false otherwise or for hole shot

### `next_rank` Next Rank Split Data Object

The next rank split data object contains information about the pilot that occupies the next higher rank at the time of crossing.

* `position` (str): rank in current race (1-8); "-" if undetermined
* `callsign` (str): callsign as entered in RotorHazard database
* `split_time` (str): formatted time difference* from current crossing pilot
* `lap_number` (str): current lap count; empty at race start, "HS"* for hole shot time
* `last_lap_time` (str): formatted time* of most recently completed lap; or time of hole shot if lap=0
* `total_time` (str): formatted race clock* at time of most recently completed crossing

### `first_rank` First Rank Split Data Object

The first rank split data object contains information about the pilot that occupies the highest rank (1) at the time of crossing.

* `position` (str): rank in current race (1-8); "-" if undetermined
* `callsign` (str): callsign as entered in RotorHazard database
* `split_time` (str): formatted time difference* from current crossing pilot
* `lap_number` (str): current lap count; empty at race start, "HS"* for hole shot time
* `last_lap_time` (str): formatted time* of most recently completed lap; or time of hole shot if lap=0
* `total_time` (str): formatted race clock* at time of most recently completed crossing

## Usage Notes

* Values marked with "*" may change with server language selection
* Formatted values are typically "m:ss.sss" but adjust for times <10m.
* The next lap split and first lap split objects may not be delivered if they are invalid (for example, pilot occupies highest rank)
* Splits against the next rank SHOULD be prepended with a positive sign: "+1:23.456"
* Splits against the following pilot become available when that pilot crosses. Should this information be desired, implementers must read all crossing events to determine when a matching result is received in the Next Rank Split data object. The following pilot's split is the `split_time` in the Next Rank Split data object.
* Splits against the following rank SHOULD be prepended with a negative sign: "-1:23.456"
* Win conditions often change what information is most important to pilots. Implementers should consider revising the display based on this value.
