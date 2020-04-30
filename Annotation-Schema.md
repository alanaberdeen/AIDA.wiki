# Annotation Schema
Annotation data is stored as a json file with the following format. 

## Structure
For now, the schema is restrained to a simple case -  the annotation markup in a single image. The data is stored hierarchically in the following structure, each of the parts can be explored in detail below:

* [header](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Header) 
* [annotation](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Annotation) 
  * layers
    * [layer](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Layer)
      * items
        * [rectangle](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Rectangle)
        * [circle](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Circle)
        * [overlay](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Overlay)
        * [path](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Path)
          * segments
            * [segment](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Segment)
              * [point](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Point)

### Header
Meta information about the annotation file.

| Property | Type   | Required | Details                                              | 
|----------|--------|----------|------------------------------------------------------|
|version   |`number`| true     |Annotation schema version                             |
|timestamp |`number`| true     |Timestamp specifying when annotation file was created |


### Annotation
The top level object that holds all the items contained in the annotation project.

| Property | Type   | Required | Details                                      | 
|----------|--------|----------|----------------------------------------------|
|name      |`string`| false    |A descriptive name for the annotation project.|
|layers    |`array` | true     |An array of [`layer`](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Layer) objects.|

### Layer
An object describing a layer in the project. It is often useful to separate different parts of image annotation into groups that can be independently controlled in the view.

| Property | Type    | Required | Details                                                 | 
|----------|---------|----------|---------------------------------------------------------|
|items     |`array`  | true     |An array of [`item`](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Item) objects.|
|name      |`string` | false    |A descriptive name for the layer.                        |
|opacity   |`number` | false    |The opacity of the layer as a value between 0 and 1.     |
|type      |`string` | false    |`overlay` if layer contains an image, otherwise `paths`. |


### Item
The annotation item.  This object describes a mark in the annotation project. There are some properties that are common between all item types and further additional properties that are dependent on the item type.
 
There are four different types of item: 
1. [rectangle](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Rectangle)
2. [circle](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Circle)
3. [overlay](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Overlay)
4. [path](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema#Path) 

| Property | Type   | Required | Details                                                     | 
|----------|--------|----------|-------------------------------------------------------------|
|class     |`string`| false    |The item's class. An alternative to layer for grouping items.|
|type      |`string`| true     |The item type. This defines how the item will be drawn.      |
 
### Rectangle
A rectangular item. Commonly used to describe a region of interest or the bounding box around a particular element. The properties defined below are **additional to those defined for the base item object**.

| Property | Type   | Required | Details            | 
|----------|--------|----------|--------------------|
|x         |`number`| true     |The left coordinate.|
|y         |`number`| true     |The top coordinate. |
|width     |`number`| true     |The item width.     |
|height    |`number`| true     |The item height.    |

### Circle
A circular item. The properties defined below are **additional to those defined for the base item object**. 

| Property | Type   | Required | Details                       | 
|----------|--------|----------|-------------------------------|
|center    |`point` | true     |The center point of the circle.|
|radius    |`number`| true     |The radius of the circle.      |

### Overlay
An overlay item. This items is used to overlay another deepZoom image on-top of the base image. Useful for segmentation masks. The properties defined below are **additional to those defined for the base item object**. 

| Property | Type   | Required | Details                                            | 
|----------|--------|----------|----------------------------------------------------|
|source    |`string`| true     |The url source to fetch the overlay image file from.|
|fileType  |`string`| true     |The overlay file type. For example `dzi`.           |

### Path
A path item. The path is the most flexible annotation item, it is defined by a sequence of segments: points and handles that define the shape of the path. The properties defined below are **additional to those in the base item object.**

| Property | Type    | Required | Details                                         | 
|----------|---------|----------|-------------------------------------------------|
|segments  |`array`  | true     |An array of segment objects that define the path.|
|closed    |`boolean`| false    |Specifies whether the path is closed. A closed path has the first and last segments connected. Defaults to false.|

### Segment
The points through which the path object passes. Each segment has an anchorPoint and **optional** handleIn and/or handleOut that describe the tangents to the path at either side of the anchor. A segment can be specified as an `object` or an `array`. Array serialisation is recommended. 

`[point[, handleIn[, handleOut]]]`

|          | Type    | Required | Details                                         | 
|----------|---------|----------|-------------------------------------------------|
|point     |`point`  | true     |The anchor point of the segment.                 |
|handleIn  |`point`  | false    |The handle point relative to the anchor point of the segment that describes the inward segment tangent.|
|handleOut |`point`  | false    |The handle point relative to the anchor point of the segment that describes the outward segment tangent.|

### Point
The point object represents a coordinate position in the two dimensional space. A point can be specified as an `object` or an `array`. Array serialisation is recommended. 

`[x, y]`

|          | Type   | Required | Details            | 
|----------|--------|----------|--------------------|
|x         |`number`| true     |The left coordinate.|
|y         |`number`| true     |The top coordinate. |