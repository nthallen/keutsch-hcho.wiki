This page describes some of the built-in commands that can be used to change data collection and other settings. 

## Selecting Inter-scan Period
The period between scans is controlled by the algorithm, and there are 4 different controlling states. These states can be started with the commands:
```
> SWStat Chop Start 1 Minute Scan Interval
> SWStat Chop Start 5 Minute Scan Interval
> SWStat Chop Start 10 Minute Scan Interval
> SWStat Chop Start 30 Minute Scan Interval
```
Each of these begins with a scan, wait for the new online position to be calculated and set, then goes into chop mode, returning to start another scan after the appropriate interval. In all cases, a new scan can be triggered early by issuing the command:
```
> SWStat Time Warp
```
## Dithering while chopping
Dithering the online position can be enabled or disabled with the commands:
```
> SWStat Chop Dither Enable
> SWStat Chop Dither Disable
```
The default currently is disabled.

## Peak Detection Enable/Disable
By default, a new online position is calculated and set at the conclusion of any scan. This behavior can be enabled or disabled with the commands:
```
> SWStat Peak Detect Disable
> SWStat Peak Detect Enable
```

