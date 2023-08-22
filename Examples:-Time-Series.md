# Purpose

Several example scripts are given below to illustrate how to produce time series plots in a variety of formats using the OpenDSS SciVis package. 

# Time Series Example 01

How to plot a time series of all power system quantities in a CSV File.

A first example of how to plot all quantities in an OpenDSS CSV file. The Python code is kept to a minimum.

It supports the following arguments as options. 

_-noshow : No figure is shown if this flag is present_

_-nosave : No figure is saved if this flag is present_

They can be invoked from a command line as, for example, to not show the plot to allow batch execution: 

`python example01.py -noshow`

All functions in the OpenDSS SciVis library are designed to only work with one-dimensional arrays, e.g. time series of power system variables for a given component in a power grid. The one-dimensional data are read in as dictionaries via Comma, Separated, Value (CSV) files:

filename = 'SimpleDemo_Mon_g1out_1'
data = osv.read_element_data(filename)

The plot is written to a file in Portable Network Graphics (PNG) format, see plt.savefig() below. Other formats are available by specifying the appropriate file suffix for graphics supported by matplotlib. 

The data used in this example is for a simulated event consisting of a 3-phase fault to ground with zero impedance on the high voltage side of the station transformer (bus HT). The fault is cleared after 70 ms and the simulation continues until 5s. This is named the simple Dynamic Kundur case because it replicates a single machine infinite bus example in the textbook Kundur (1994), p. 732, Example 12.2. 

The functions used here from the OpenDSS_SciVis library read the files output by OpenDSS in Comma Separated Value (CSV) format. The first row of the latter is a header describing the the quantities stored in each column, their units, etc., as shown below.

|hour |t (sec) |Frequency |Theta (Deg) |Vd      |PShaft    |dSpeed (Deg/sec)  |dTheta (Deg)|
|---- |------- |--------- |----------- |---     |------    |----------------  |------------|
|0    |0.001    |60      |41.7727     |1.16259  |2.00E+09  |-9.26E-05         |-9.00E-10|
|0    |0.002    |60      |41.7727     |1.16259  |2.00E+09  |-9.26E-05         |-2.43E-09|
...

The first two columns contain the time evolution in hours & seconds while the third and 
subsequent columns indicate monitored quantities.

|Quantity |Description |
|-------- |----------- |
|Frequency (Hz)  |network frequency (fundamental frequency, typical nominal values are 50 or 60 Hz)|
|Theta (Deg)     |rotor angle of the synchronous machine (generator)|
|Vd              |direct axis voltage of the generator terminal bus|
|PShaft          |shaft power or mechanical from prime mover (typically a hydro, gas or steam turbine that spins the generator to generate electricity)|
|dSpeed (Deg/sec)|speed deviation of synchronous machine. This should be zero in steady state and vary after/during disturbances|
|dTheta (Deg)    |angular deviation of synchronous machine rotor. Should be zero in steady state and vary after a disturbance|

Reference: 

Kundur, Prabha (1994) Power System Stability and Control, McGraw Hill, New York, New 
  York, pp. 1176.

![](https://github.com/kevinwuw/OpenDSS_SciVis/blob/main/Examples/example01.png)

# Time Series Example 02

How to plot a time series of single power system quantity in a CSV File.

A second example of how to plot a specific quantity in an OpenDSS CSV file, in this case frequency as a function of time. 

It supports the following arguments as options. 

_-noshow : No figure is shown if this flag is present_

_-nosave : No figure is saved if this flag is present_

They can be invoked from a command line as, for example, to not show the plot to allow batch execution: 

`python example02.py -noshow`

All functions in the OpenDSS SciVis library are designed to only work with one-dimensional arrays, e.g. time series of power system variables for a given component in a power grid. The one-dimensional data are read in as dictionaries via Comma, Separated, Value (CSV) files:

filename = 'SimpleDemo_Mon_g1out_1'
data = osv.read_element_data(filename)

The plot is written to a file in Portable Network Graphics (PNG) format, see plt.savefig() below. Other formats are available by specifying the appropriate file suffix for graphics supported by matplotlib. 

The data used in this example is for a simulated event consisting of a 3-phase fault to ground with zero impedance on the high voltage side of the station transformer (bus HT). The fault is cleared after 70 ms and the simulation continues until 5s. This is named the simple Dynamic Kundur case because it replicates a single machine infinite bus example in the textbook Kundur (1994), p. 732, Example 12.2. 

The functions used here from the OpenDSS_SciVis library read the files output by OpenDSS in Comma Separated Value (CSV) format. The first row of the latter is a header describing the the quantities stored in each column, their units, etc., as shown below.

|hour |t (sec) |Frequency |Theta (Deg) |Vd      |PShaft    |dSpeed (Deg/sec)  |dTheta (Deg)|
|---- |------- |--------- |----------- |---     |------    |----------------  |------------|
|0    |0.001    |60      |41.7727     |1.16259  |2.00E+09  |-9.26E-05         |-9.00E-10|
|0    |0.002    |60      |41.7727     |1.16259  |2.00E+09  |-9.26E-05         |-2.43E-09|
...

The first two columns contain the time evolution in hours & seconds while the third and subsequent columns indicate monitored quantities.

|Quantity |Description |
|-------- |----------- |
|Frequency (Hz)  |network frequency (fundamental frequency, typical nominal values are 50 or 60 Hz)|
|Theta (Deg)     |rotor angle of the synchronous machine (generator)|
|Vd              |direct axis voltage of the generator terminal bus|
|PShaft          |shaft power or mechanical from prime mover (typically a hydro, gas or steam turbine that spins the generator to generate electricity)|
|dSpeed (Deg/sec)|speed deviation of synchronous machine. This should be zero in steady state and vary after/during disturbances|
|dTheta (Deg)    |angular deviation of synchronous machine rotor. Should be zero in steady state and vary after a disturbance|

Reference: 

Kundur, Prabha (1994) Power System Stability and Control, McGraw Hill, New York, New 
  York, pp. 1176.

![](https://github.com/kevinwuw/OpenDSS_SciVis/blob/main/Examples/example02.png)

# Time Series Example 03

How to plot time series of multiple power system quantities in a CSV File.

A third example of how to plot a subset of quantities in an OpenDSS CSV file with user specified axes limits. The time range is limited to [0,4] seconds and the range of the variables to: 

Frequency: [59, 61]
Theta:     [0, 100]
dSpeed:    [None, None]
dTheta:    [None, None]

This example supports the following arguments as options. 

It supports the following arguments as options. 

_-noshow : No figure is shown if this flag is present_

_-nosave : No figure is saved if this flag is present_

They can be invoked from a command line as, for example, to not show the plot to allow batch execution: 

`python example03.py -noshow`

All functions in the OpenDSS SciVis library are designed to only work with one-dimensional arrays, e.g. time series of power system variables for a given component in a power grid. The one-dimensional data are read in as dictionaries via Comma, Separated, Value (CSV) files:

filename = 'SimpleDemo_Mon_g1out_1'
data = osv.read_element_data(filename)

The plot is written to a file in Portable Network Graphics (PNG) format, see plt.savefig() below. Other formats are available by specifying the appropriate file suffix for graphics supported by matplotlib. 

The data used in this example is for a simulated event consisting of a 3-phase fault to ground with zero impedance on the high voltage side of the station transformer (bus HT). The fault is cleared after 70 ms and the simulation continues until 5s. This is named the simple Dynamic Kundur case because it replicates a single machine infinite bus example in the textbook Kundur (1994), p. 732, Example 12.2. 

The functions used here from the OpenDSS_SciVis library read the files output by OpenDSS in Comma Separated Value (CSV) format. The first row of the latter is a header describing the the quantities stored in each column, their units, etc., as shown below.

|hour |t (sec) |Frequency |Theta (Deg) |Vd      |PShaft    |dSpeed (Deg/sec)  |dTheta (Deg)|
|---- |------- |--------- |----------- |---     |------    |----------------  |------------|
|0    |0.001    |60      |41.7727     |1.16259  |2.00E+09  |-9.26E-05         |-9.00E-10|
|0    |0.002    |60      |41.7727     |1.16259  |2.00E+09  |-9.26E-05         |-2.43E-09|
...

The first two columns contain the time evolution in hours & seconds while the third and subsequent columns indicate monitored quantities.

|Quantity |Description |
|-------- |----------- |
|Frequency (Hz)  |network frequency (fundamental frequency, typical nominal values are 50 or 60 Hz)|
|Theta (Deg)     |rotor angle of the synchronous machine (generator)|
|Vd              |direct axis voltage of the generator terminal bus|
|PShaft          |shaft power or mechanical from prime mover (typically a hydro, gas or steam turbine that spins the generator to generate electricity)|
|dSpeed (Deg/sec)|speed deviation of synchronous machine. This should be zero in steady state and vary after/during disturbances|
|dTheta (Deg)    |angular deviation of synchronous machine rotor. Should be zero in steady state and vary after a disturbance|

Reference: 

Kundur, Prabha (1994) Power System Stability and Control, McGraw Hill, New York, New 
  York, pp. 1176.

![](https://github.com/kevinwuw/OpenDSS_SciVis/blob/main/Examples/example03.png)

# Time Series Example 04

How to create a plot showing change of power system quantity with time.

A fourth example of how to create a plot of frequency over time that is sub-sampled by 60 and displayed using markers of blue semi-transparent circles (alpha = 0.2). 

This example supports the following arguments as options. 

It supports the following arguments as options. 

_-noshow : No figure is shown if this flag is present_

_-nosave : No figure is saved if this flag is present_

They can be invoked from a command line as, for example, to not show the plot to allow batch execution: 

`python example04.py -noshow`

All functions in the OpenDSS SciVis library are designed to only work with one-dimensional arrays, e.g. time series of power system variables for a given component in a power grid. The one-dimensional data are read in as dictionaries via Comma, Separated, Value (CSV) files:

filename = 'SimpleDemo_Mon_g1out_1'
data = osv.read_element_data(filename)

The plot is written to a file in Portable Network Graphics (PNG) format, see plt.savefig() below. Other formats are available by specifying the appropriate file suffix for graphics supported by matplotlib. 

The data used in this example is for a simulated event consisting of a 3-phase fault to ground with zero impedance on the high voltage side of the station transformer (bus HT). The fault is cleared after 70 ms and the simulation continues until 5s. This is named the simple Dynamic Kundur case because it replicates a single machine infinite bus example in the textbook Kundur (1994), p. 732, Example 12.2. 

The functions used here from the OpenDSS_SciVis library read the files output by OpenDSS in Comma Separated Value (CSV) format. The first row of the latter is a header describing the the quantities stored in each column, their units, etc., as shown below.

|hour |t (sec) |Frequency |Theta (Deg) |Vd      |PShaft    |dSpeed (Deg/sec)  |dTheta (Deg)|
|---- |------- |--------- |----------- |---     |------    |----------------  |------------|
|0    |0.001    |60      |41.7727     |1.16259  |2.00E+09  |-9.26E-05         |-9.00E-10|
|0    |0.002    |60      |41.7727     |1.16259  |2.00E+09  |-9.26E-05         |-2.43E-09|
...

The first two columns contain the time evolution in hours & seconds while the third and subsequent columns indicate monitored quantities.

|Quantity |Description |
|-------- |----------- |
|Frequency (Hz)  |network frequency (fundamental frequency, typical nominal values are 50 or 60 Hz)|
|Theta (Deg)     |rotor angle of the synchronous machine (generator)|
|Vd              |direct axis voltage of the generator terminal bus|
|PShaft          |shaft power or mechanical from prime mover (typically a hydro, gas or steam turbine that spins the generator to generate electricity)|
|dSpeed (Deg/sec)|speed deviation of synchronous machine. This should be zero in steady state and vary after/during disturbances|
|dTheta (Deg)    |angular deviation of synchronous machine rotor. Should be zero in steady state and vary after a disturbance|

Reference: 

Kundur, Prabha (1994) Power System Stability and Control, McGraw Hill, New York, New 
  York, pp. 1176.

![](https://github.com/kevinwuw/OpenDSS_SciVis/blob/main/Examples/example04.png)
