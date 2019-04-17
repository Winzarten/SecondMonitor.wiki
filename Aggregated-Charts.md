# Introduction

## Openning Aggregated Chart

# List of Aggregated charts currently present

## Histogram
Histogram shows the timed percentage distribution of measured values. In other words, it shows what percentage of all meassurement was the value in the band represented by the bar. Important property of histogram chart is the band size, which

### RPM Histogram
* **Filter:** None
* **Description**: RPM Histogram shows % of time spent in each RPM band. It shows one chart for all gears and then seperate, smaller chart, for each gear. This chart is usefull to see if you're spending the majority of time in the usefull RPM range, and to see how much time you don't.

### Suspension Velocity Histogram
* **Filter:** None
* **Description**: Suspension Velocity Histogram shows the % of time the suspension is moving at a speed represented by the band. This is usefull for damper finetuning. Each wheel has it's own chart. There are few basic properties to look at this chart.
  * Height of 0 band: Looking at the 0 band on each of the 4 charts tells us about the relative stiffness of suspension on each wheel. Considering the spring stiffness is the same, a higher 0 band means that the dampers are stiffer. Equally a lower band means that the dampers are softer.
  * Histogram Symmetry: In most cases you're aiming for a symmetric histogram, centered at 0, because that means that bump and rebound dissipate equal amount of energy. If the suspension spents more time in bump region, then softening the bumps or stiffening the rebounds should make the chart more symmetric. The the same logic applies to the rebound area, if the chart is skewed in that direction, then softening the rebound or stiffening the bumb should make the chart more symmetric. In downforce cars rebound damping can be used to influence the attitude of the car, in such cases the chart will most likley not be symmetrical. 


## Scatter plot