# Toolbar
The Toolbar inherits the main functions from GIMLi's polytools among other tools.
![image](https://github.com/frodo4fingers/gimod/blob/dev/screenshots/01_1toolbar.png)

## load a sketch
On the far left the first button holds a function to load an image. Either to create polys by automatic recognization ([OpenCV](http://opencv.org/downloads.html)) or you check "as background" and draw after the lines by hand. If you take the automated way the first two boxes are defining the threshold from the image as a b/w picture. So a contrast is defined and the algorithm may find the lines you are looking for. If that is the case the third box sets a certain density of the dots. Since every dot will be a node in the mesh later, it is recommended to set a higher number so the path of dots appears more loose. The fourth box contains the number of found polygons sorted by decreasing size of the area included by the path. If the figure depicts what you want it to, click the button to the right with the "play" symbol. The figure will be translated in to a polygon.

## polytools
The next five buttons represent the the main polytools functions. Click on a tool to use it. From left to right: createWorld, createPolygon, createRectangle, createCircle, createLine.
+ createWorld
    + Create your main modelling area by holding down the left mouse button and "span the world". Releasing again the model world will be created. If the spanned area is too small have a look in the matplotlib toolbar at the bottom of the figure to reset the viewed range *or* since the world is listed in the tree view to the left, handle the ranges there and redraw the table with the button below.
+ createPolygon
    + Creates a polygon by clicking around. With a doubleclick the creation is finished and the polygon will be closed automatically in the process.
+ createRectangle
    + Pretty much the same as createWorld.
+ createCircle
    + Again the same but very round.
+ createLine
    + Creates a line... **currently buggy!**

## marker positions
Since loading a sketch or creating a freaky one with the polytools may result in a marker postion outside the polygon, this tool is needed. Activating this function results in plotting a red dot for each polygon at the current marker position. You can move these dots to their proper destination and accept the changes by clicking the button again. **for now that only makes sense with irregular polygons**

# TreeView and plotting area
Below the toolbar is the treeView on the left. The tab "poly properties" holds the information (the arguments) to every polygon made. It is refreshed with every new polygon that will be drawn. Things like changing the size of the world, rectangle and radius of a circle or the position can be made here. Assigning physical parameters to each polygon/region needs to be done in the "Attribute" cell. These need to be filled if you want to plot the attributes via the checkbox below the treeView.
The second tab "mesh options" holds the tools to mesh the area and assign the attributes to the mesh.
The plot area is a simple matplotlib plot with the standard toolbar.
Below the treeView/tabs are a few more functions. The arrows to the left and right represent the functions "undo" and "redo" and are pointing towards the polygons you just made. If the attribute cells are filled correctly, you may plot them by first checking the "plot attributes" and then clicking the refresh/redraw button. This will read the whole information stored in the treeView and plot it again. The disk saves the poly-file.

# Statusbar
On the bottom of the GUI is the Statusbar. It should only show valuable information to everything made and created. If something is wrong, it will also be shown there. The full potential hasn't yet been used...
![image](https://github.com/frodo4fingers/gimod/blob/dev/screenshots/01_toolbar.png)