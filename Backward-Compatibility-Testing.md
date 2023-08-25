# Summary

A script is available for backward compatibility testing of the OpenDSS_SciVis package when implementing updates or new capabilities. This is done to ensure code updates retain backward compatibility of the diagrams created, and to safeguard the occurrence of bugs when new capabilities are implemented. This is accomplished by comparing the images in the plots created by the example scripts against the reference ones posted on GitHub, e.g. example01.png with respect to example01_ref.png. 

The [test_plots.py](https://github.com/kevinwuw/OpenDSS_SciVis/blob/main/Test/test_plots.py) script facilitates identification of undesired side effects of updates related to the generation of time series plots using the existing examples.

It supports the following arguments as options. 

_-clean_files : Delete new files if this flag is present_

_-h : help_

It can be invoked from a command line as, for example, to remove the new files:

`$ python test_plots.py -clean_files`

# How It Works

The python scripts executed are those assigned to the `SCRIPTS_TESTED` constant in test_plots.py and that reside in the **Examples** folder. These scripts are executed without displaying the plots but write new example graphics files. 

The new files are compared pixel-wise with the previously existing example graphic files and a percentage change is displayed for each example.

Percentage change: 100% * sum of pixel color differences / mean colors intensity

Some image files are generated with different width/height depending on the system. When the size of the current image and the size of the new image are different, both are resized to have the same size and then compared. This is reported in the script output if it occurs.

Changes less than 2% may be considered negligible (GOOD). Between 2% and 10% should be double checked (CHECK). More than 10% is a probable case of a difference arising due to a bug (BAD). Note that the resized images are expected to have bigger 'distances' due to changes caused by the resizing step, and that these percentage thresholds were taken arbitrarily. The test_plot script reports these outcomes according to the percentage. 

# List of Scripts

The list of scripts to be processed must be assigned to `SCRIPTS_TESTED` as a list of tuples, and can make use of regular expressions (regex) for filename pattern matching that is supported by the glob module. For example, to process all time series plot scripts:

`SCRIPTS_TESTED = ("example*[0-9].py", ) # must be a tuple`

# Output

An example of the script output for only example target diagrams is shown below. The list of files are processed in sorted alphabetical order.

`$ python test_plots.py`

`Executing 2 scripts in sequence:`

 `01:   0.05% distance between 'example01_ref.png' and 'example01.png', GOOD.`

 `02:   0.00% distance between 'example02_ref.png' and 'example02.png', GOOD.`

`New files were kept after comparison.`

It is expected that test cases will be added over time as the OpenDSS_SciVis package continues to evolve. 

# Download Regression Tests

A zip file containing the scripts and PNG files needed to execute backward compatibility testing is available [here](https://github.com/PeterRochford/OpenDSS_SciVis/blob/master/Test/Test.zip). It can be found in the [Test](https://github.com/PeterRochford/OpenDSS_SciVis/blob/master/Test) folder and is provided for ease of download. 

# Author

A heartfelt thank you is given to the author for this time saving contribution that was first used in the SkillMetrics package. 

Andre D. L. Zanchetta ("adlzanchetta" in multiple social media), adlzanchetta@gmail.com

Backward Compatibility Test Script: [test_plots.py](https://github.com/kevinwuw/OpenDSS_SciVis/blob/master/Test/test_plots.py)
