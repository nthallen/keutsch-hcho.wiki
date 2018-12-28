# Displaying Graphics in QNX

Graphics are not currently loaded by default when HCHO algorithms are initialized; however, they can be easily set up using the *PhRTG Console* window. The variables that can be plotted are listed under the _Variables_ tab.

# Three Common Graphics

1. The first graphics window contains power-normalized scans, which is useful to see quickly at a glance the positioning of the online and offline positions. The variables constitute this window are _ScanNorm0_ and _ScanNorm1_.

2. The second graphics window contains three separate plots that each have their own pane. I generally have plotted the reference PMT signal (_BCtr\_0_) on the top pane, the input power meter signal (_LasIn\_mW_) on the middle pane, and the sample cell PMT signal (_BCtr\_1_) on the bottom pane.

3. The third window contains _hcho\_mr_ which provides a rough estimate of the HCHO mixing ratio. Even if the cal factor is known to be wrong, this window can still show trends in the mixing ratio over time.

# FAQs

**Q1: Can tick marks or labels be placed on the x or y-axes?**

A1: At the present time, this feature is sadly not available in QNX. As a rough guide, you can get the maximum and minimum x or y values by going to the _PhRTG Console_ window and clicking on the _X_ or _Y_ tabs.

**Q2: Can the speed at which the x-axis moves be sped up or slowed down?**

A2: Yes, click on the plot you want to change and go to the _X_ tab located in the _PhRTG Console_ window. Then, change the number next to the _Trend_ option to either speed up (lower numbers) or slow down (higher numbers) the x-axis. 

**Q3: Can I change the line color from blue so that it's easier to see on my monitor?**

A3: Yes, click on the plot you want to change color and go to the _Line_ tab located in the _PhRTG Console_ window. Green and white are generally easier to see than the default blue color. 
