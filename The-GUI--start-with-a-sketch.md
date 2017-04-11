Welcome to the GIMod wiki! Here the whole GUI will be explained and guided through thoroughly (I hope!)

## starting with a sketch you made
since model creation might be time intensive by hand you can set your chosen image as background and draw the paint polygons. At least thats the goal for now - does not work as desired... yet.
![image](https://github.com/frodo4fingers/gimod/blob/dev/screenshots/00_0background.png)

What works quite fine is the recognition of certain contrasts of the given image. You load it and set the lower and upper threshold via the first two spin boxes.
![image](https://github.com/frodo4fingers/gimod/blob/dev/screenshots/00_1polygon.png)


If the outcome is satisfactory you can set the point density via the third widget. Since every dot will be a node in the later mesh, it makes sense to reduce the density.
![image](https://github.com/frodo4fingers/gimod/blob/dev/screenshots/00_2polygonDens.png)


The information in the statusbar on the bottom left points out how many polygons were found by the algorithm [OpenCV](http://opencv.org/downloads.html) provides. The fourth widget holds the tool to show more of the found polygons.
![image](https://github.com/frodo4fingers/gimod/blob/dev/screenshots/00_3polygonDens.png)


If all that is selected you hit the play button and the structure will be converted to a polygon. On the left side the tree view holds information to every polygon made.
![image](https://github.com/frodo4fingers/gimod/blob/dev/screenshots/00_4poly.png)


In GIMLi every polygon or region gets a marker which later specifies where an attribute or parameter belongs. You might see the problem within the x-wings regions or can imagine a shape, where the center may lay out of the polygon itself. So in order not to lose a marker you can check the marker positions with <img src="https://github.com/frodo4fingers/gimod/blob/master/material/marker_check.svg" width="100%">. That option will plot a dot for every polygon in the figure and they're movable.
![image](https://github.com/frodo4fingers/gimod/blob/dev/screenshots/00_5bpoly.png)


For all polys a dot will be plotted but only for arbitrary shaped polygons moving the marker position makes sense. After shifting the marker dots you accept the changes with clicking the the button again.
![image](https://github.com/frodo4fingers/gimod/blob/dev/screenshots/00_6poly.png)
Yes, it's upside down... for now.