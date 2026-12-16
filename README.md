# TD-WG | UAV task reassignment after a failure

## Videos

Both recordings show the simulation map on the left and the time-stamped console on the right. The times below are elapsed video times.

1. [Complete test (08:11, MP4)](Video/01_Complete_Test.mp4) — The test begins with the initial assignment at 30× speed. At 04:02 the simulation slows to 5×. U1 fails at **04:12**, releasing all of S1. U3 reaches the S1 entry point at **04:48** and starts a full traversal as the simulation returns to 30×. U3 completes S1 at 07:43. The console confirms completion of all eight sectors at 08:07.
2. [Fault and reassignment (00:46, MP4)](Video/02_Fault_and_Reassignment.mp4) — This excerpt from the complete test starts five seconds before U1 fails. At **00:05**, the console reports the failure. U3 travels from S2 to the S1 entry point and begins coverage at **00:41**. The excerpt continues for five more seconds.

## Initial assignment

Five UAVs share eight sectors. The console lists each UAV's assigned sectors in execution order, together with its entry position and speed. U1 starts in S3 and then moves to S1. U3 initially covers S2.

![Initial assignments for five UAVs across eight sectors](Figures/Initial_Assignment.png)

## Fault and reassignment

The first red entry records the failure of U1 and the release of the entire sector S1. About 0.8 seconds later, the second red entry assigns all of S1 to U3. 

![Fault report for U1 followed by the reassignment of all of S1 to U3](Figures/Fault_and_Reassignment.png)

## Coverage and transfer paths

The left panel shows the recorded paths of all five UAVs. The red cross marks the location where U1 failed. The right panel shows the transfers between sectors. The green path leads from S2 to the original entry point of S1. From there, U3 covers the entire sector, including the area previously covered by U1.

![Coverage paths and fault location on the left, with sector transfers and the U3 takeover on the right](Figures/Coverage_and_Transfer_Paths.png)
