### Welcome to the otidalplan_pi wiki!

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/0.png)

## Aim

Estimate positions along a route and final ETA using data from tidal current harmonics.

## References

## Requirements

`OpenCPN 5.2.4 and above.
For the initial download an Internet connection is needed. The plugin tarball can be downloaded and imported to OpenCPN.`

## 1. What the plugin does

Set and rate of the tidal current from tidal current harmonics is used to calculate EP positions along a route and a final ETA. Courses to steer and speeds made good are available. Starting at different times the ETA for these departure times can be compared. This takes into account the different tidal currents likely to be experienced.

## 2. Install

The plugin is available in the Beta catalog of the plugin manager. After installation the otidalplan plugin is added to the list and can be enabled. 

In the list of available plugins:
![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/1.png)

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/2.png)

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/3.png)

Ready to use:

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/4.png)

And in the toolbar:

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/5.png)

Showing the plugin dialog:
![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/6.png)

## Basic method
1. Attach the tidal current stations for the planned route. This is based on DR positions and the maximum distance from the station.

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/7.png)

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/8.png)

2. Enter the name for the route containing the EP. Tick the box to show the calculated route.

3. Calculate the ETA. This creates a new route containing the EP positions.

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/9.png)

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/10.png)

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/11.png)

### Information Available

## Summary

Available from the menu:

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/12.png)

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/13.png)

## Route Table

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/14.png)

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/15.png)

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/16.png)

# Options

## GPX file

A GPX file of the EP route can be created at the same time as the new route is calculated. Tick the box to allow this.

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/17.png)

The GPX can be imported into OpenCPN using the Route and Mark Manager

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/18.png)

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/19.png)

## Tidal current harmonics

The harmonics installed with OpenCPN may not cover the area you are navigating. Another set of harmonics can be used by selecting the folder containing HARMONIC.idx.

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/20.png)

## Adjust accuracy

The tidal current stations associated with a route are used based on DR and maximum distance from that DR. By adjusting these two parameters greater accuracy may be achieved.

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/21.png)

## Use different departure times.

![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/22.png)

The Summary table from the menu shows the effect of using different departure times:


![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/24.png)

Route with EP positions can be charted from the list of routes:


![0](https://github.com/Rasbats/otidalplan_pi/blob/master/docs/images/23.png)
