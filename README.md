# TD-WG | UAV task reassignment after a failure

## Videos

Both recordings show the simulation map on the left and the time-stamped console on the right. The times below are elapsed video times.

1. [Complete test (08:24, MP4)](Video/01_Complete_Test.mp4) — From initial assignment to completion of all eight sectors. Start at **04:04** to see the simulation slow from 30× to 5×. U1 fails at **04:15**, and U3 resumes coverage at **04:37**. The simulation returns to 30× at 04:59. The console confirms completion at 08:20.
2. [Fault and reassignment (01:30, MP4)](Video/02_Fault_and_Reassignment.mp4) — U1 fails at **00:20**. The console reports the reassignment about 0.8 seconds later. U3 reaches the interruption point at **00:42** and resumes coverage.

## Initial assignment

Five UAVs share eight sectors. The console lists each UAV's assigned sectors in execution order, together with its entry position and speed. U1 starts in S3 and then moves to S1. U3 initially covers S2.

![Initial assignments for five UAVs across eight sectors](Figures/Initial_Assignment.png)

## Fault and reassignment

The two red entries near the bottom of the log show the sequence of events. At 21:06:52.889, the console reports that U1 has failed while covering S1. At 21:06:53.703, it reports that U3 has been assigned the remaining portion of S1.

![Fault report for U1 followed by the reassignment of the remaining portion of S1 to U3](Figures/Fault_and_Reassignment.png)

## Coverage and transfer paths

The left panel marks the location of the U1 fault with a red cross. Solid lines show recorded paths, and dashed lines show the remaining plan. The right panel isolates the transfers between sectors, including the route from S2 to S1 that U3 takes to reach the interrupted task.

![Coverage paths and fault location on the left, with sector transfers and the U3 takeover on the right](Figures/Coverage_and_Transfer_Paths.png)
