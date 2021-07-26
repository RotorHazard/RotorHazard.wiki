The Adaptive Calibration feature of RotorHazard adjusts the calibration points for each node when a race begins, based on the stored history of previous races. Because it uses race history, the algorithm works best if the data in the database is accurate.

When you first begin a new event, there is no race history and calibration must be done manually. Run a practice and use the Marshaling feature afterward to set calibration points for each pilot. Save your practice race to the database. (You may wish to assign your practice heats to a dedicated race class to simplify reviewing the event results later on.)

Begin running your races. If you encounter a race with a missed lap, save the race as soon as it concludes and use the marshaling feature to correct the miss. Doing this trains the adaptive calibration algorithm to what should have worked for that pilot. Future runs for these pilots (in these seats) will refer back to the revised calibration points. In this way, if a pilot changes gear, only one race should need to be corrected in order to add the updated calibration points into the race history.

Adaptive Calibration DOES:
* adjust based on previous runs for the current pilot in this seat
* weight races in the current class more heavily than those from other classes
* weight more recent races more heavily than older races

Adaptive Calibration does NOT:
* use values for a pilot from a different seat—each node has an individual frequency response, so values are not transferable between seats
* set calibration points at the beginning of an event before race history exists
* change calibration points to react to a new quad that has not yet raced in this event—adaptive calibration works from saved race history

Adaptive Calibration does not function when the timer is connected to LiveTime. Because information about what pilot is flying in each race is not provided by LiveTime, RotorHazard does not have race history available for the algorithm to use.