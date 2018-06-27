# Displaying Graphics in QNX

Graphics are not currently loaded by default when HCHO algorithms are initialized; however, they can be easily set up using the *PhRTG Console* window. The variables that can be plotted are listed under the _Variables_ tab.

# Common Graphics

During instrument operation, I personally have found two windows of graphics the most useful to display without cluttering up screen real estate.

1. The first graphics window contains power-normalized scans, which is useful to see quickly at a glance the positioning of the online and offline positions. The variables constitute this window are _ScanNorm0_ and _ScanNorm1_.

2. The second graphics window contains three separate plots that each have their own pane. I generally have plotted the reference PMT signal (_BCtr\_0_) on the top pane, the input power meter signal (_LasIn\_mW_) on the middle pane, and the sample cell PMT signal (_BCtr\_1_) on the bottom pane.

# Other useful comments

[Mention changing line color, rate of graphics update, autoscaling, the fact that there's no numbering on the axes, and verify above variables]

