Welcome to the Cell-averaging-constant-false-alarm-rate-CFAR- wiki!

# Constant false alarm rate (CFAR)
Constant false alarm rate (CFAR) detection refers to a common form of adaptive algorithm used in radar systems to detect target returns against a background of noise, clutter and interference.[1]

# Cell-averaging CFAR
In most simple CFAR detection schemes, the threshold level is calculated by estimating the level of the noise floor around the cell under test (CUT). This can be found by taking a block of cells around the CUT and calculating the average power level. To avoid corrupting this estimate with power from the CUT itself, cells immediately adjacent to the CUT are normally ignored (and referred to as "guard cells"). A target is declared present in the CUT if it is both greater than all its adjacent cells and greater than the local average power level. The estimate of the local power level may sometimes be increased slightly to allow for the limited sample size. This simple approach is called a cell-averaging CFAR (CA-CFAR).

Other related approaches calculate separate averages for the cells to the left and right of the CUT, and then use the greatest-of or least-of these two power levels to define the local power level. These are referred to as greatest-of CFAR (GO-CFAR) and least-of CFAR (LO-CFAR) respectively, and can improve detection when immediately adjacent to areas of clutter.
![Constant False Alarm Rate(CFAR). The center is the cell under test. The two adjacent cells are added and multiplied by a constant to establish a threshold. Detection occurs when the cell under test exceeds the threshold.](https://upload.wikimedia.org/wikipedia/commons/f/f0/Constant_false_alarm_rate.png)
_Constant False Alarm Rate(CFAR). The center is the cell under test. The two adjacent cells are added and multiplied by a constant to establish a threshold. Detection occurs when the cell under test exceeds the threshold._

# Sophisticated CFAR approaches
More sophisticated CFAR algorithms can adaptively select a threshold level by taking a rigorous account of the statistics of the background in which targets are to be detected. This is particularly common in maritime surveillance (radar) applications, where the background of sea clutter is particularly spikey and not well approximated by additive white Gaussian noise. This is a difficult detection problem, as it is difficult to differentiate between spikes due to the sea surface returns and spikes due to valid returns from, for example, submarine periscopes. The K-distribution is a popular distribution for modelling sea clutter characteristics.
# References
[1] Scharf, Louis L. Statistical Signal Processing: Detection, Estimation, and Time Series Analysis. Addison Wesley, NY. ISBN 0-201-19038-9.
