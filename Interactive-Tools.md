# Tools 
The AIDA interface has several interactive drawing tools. 

## Lock-view 
The **Lock-view Tool** allows you to toggle the user control for pan and zoom. When the view is un-locked, the image and annotation content are synced so that they are correctly panned and scaled.

> Shortcut key: L

## Move 
The **Move Tool** allows you to select objects on your page. Once selected, you can move and resize the object.
To select multiple objects, either shift-click each object on the page in turn to select or click-and-drag to draw a rectangular marquee around the object(s). To deselect an already selected object, shift-click it.

> Shortcut key: V

## Node
The **Node Tool** is used to edit existing paths. 
First, select an object with the node tool, the anchor nodes defining the path or shape will be displayed. You can either adjust the anchor node itself by dragging it to a different position or, alternatively adjust the node's handles by selecting the anchor and pulling the displayed handles. 

> Shortcut key: A

## Circle
The **Circle Tool** is used to draw circular objects. 
Circles are added to the currently active annotation layer on mouse clicks. The default circle size can be adjusted by click-dragging the tool to a different radius. 

> Shortcut key: C

## Rectangle
The **Rectangle Tool** is commonly used to define regions of interest or bounding boxes around objects in an image. Click and drag to define the size of the shape. The anchor points can then be manually adjusted using the [Node Tool](https://github.com/alanaberdeen/AIDA/wiki/Interactive-Tools#node). 

> Shortcut key: R

## Pen
The **Pen Tool** is used to precisely draw paths and shapes. To plot a path, click to drop an anchor point. To finish drawing a path click once more on the final node. To finish and close the path click on the first node. 
The path is smoothed after each anchor point is added. 

> Shortcut key: P

## Pencil
The **Pencil Tool** is use to draw free-hand paths. As you draw, nodes are automatically created. To finish drawing the path release the mouse. To draw a closed path, release the mouse close to the first node in the path. After the path is drawn, it can be adjusted with the [Node Tool](https://github.com/alanaberdeen/AIDA/wiki/Interactive-Tools#node). 

> Shortcut key: M

## Polygon
The **Polygon Tool** creates a closed polygon path with sharp corners.

## Delete
The **Delete Tool** is used to delete objects via clicking on them. Objects are removed from the annotation markup project. 