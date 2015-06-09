# How to use Silverspoon Visualizer
In this wiki page you will find documentation on how to use Silverspoon Visualizer.
## What it does
Silverspoon Visualizer loads input XML file describing layout of Camel route configuration and then it will get visualized into board sketch. You can choose one of the three board layouts: BeagleBoneBlack, Raspberry Pi B+, CubieBoard 2. Output is an SVG file.

## Simple walkthrough
When you open the app, you are presented with simple yet powerful GUI.
![](http://s8.postimg.org/xyvb43rrp/Screenshot_2015_06_08_20_35_08.png)

Click on "Load from file" in order to bring up file finder. Select your desired input XML file.
![](http://s8.postimg.org/wmi7fyjpx/Screenshot_2015_06_08_20_37_05.png)

Or you can directly enter text into text area. Loaded file will populate text area above the button.
![](http://s8.postimg.org/6pjxplqol/Screenshot_2015_06_08_20_37_19.png)

Don't forget to select proper board on the right in order to prevent an error such this one:
![](http://s8.postimg.org/ov1hhefkl/Screenshot_2015_06_08_19_23_11.png)

Click on generate and generated .html will be opened in your default application for .html files. (Hopefully your browser.)
![](http://s8.postimg.org/iwno75wlx/Screenshot_2015_06_08_20_38_06.png)
![](http://s8.postimg.org/iimc7kcid/Screenshot_2015_06_08_20_38_39.png)

If you want to save the generated SVG file, follow the instruction there, or go to the root folder of the Silverspoon Visualizer and SVG file along with HTML file should be located there.

# Under the hood
## Parser
### Author: Norbert Slivka  
##### Project report: [docbook](https://github.com/jpancik/PB138-Silverspoon/blob/master/project_report/slivka_report.xml) | [pdf](https://github.com/jpancik/PB138-Silverspoon/blob/master/project_report/slivka_report.pdf)  

The parser was designed as separate part of this project with strong emphasis on scalability. It provides API for anyone to use its output but also has string output built in for convenience of other developers. The parser takes the document as an input and outputs our own custom object forest-like structure written in pure Java. 

## SVG generator
### Author: Martin Zilak  
##### Project report: [docbook](https://github.com/jpancik/PB138-Silverspoon/blob/master/project_report/zilak_report.xml) | [pdf](https://github.com/jpancik/PB138-Silverspoon/blob/master/project_report/zilak_report.pdf)  

SVG generation uses Apache Batik SVG Toolkit library. For each board, there exists an SVG template of it, which contains it's simplified graphical representation. Only parts that contain route are always generated, other ones are already in the template. Route parts that are generated in code are then added to the template of selected board. If needed, the board is stretched in width in order to accommodate the width of the generated graphical representation of route.

## GUI
### Author: Juraj Pancik  
##### Project report: [docbook](https://github.com/jpancik/PB138-Silverspoon/blob/master/project_report/pancik_report.xml) | [pdf](https://github.com/jpancik/PB138-Silverspoon/blob/master/project_report/pancik_report.pdf)  

GUI is standard Swing app in Java.