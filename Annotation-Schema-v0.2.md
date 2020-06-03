# Schema

Version: 0.2

How we define annotation data in AIDA.

## Introduction

This schema draws heavily on the [GeoJSON spec](https://tools.ietf.org/html/rfc7946). Tom MacWright's [well thought-out explanation](https://macwright.org/2015/03/23/geojson-second-bite.html) is great reference to understand the ideas behind GeoJSON which have fed directly into this. We depart a little from GeoJSON to more easily accommodate smooth curves. Curves were left out of GeoJSON due to difficulty defining them on a spheroid geoid planet - a problem we fortunately don't face.

Additionally, this also builds on the classes defined in [PaperJS](http://paperjs.org/); the library used to actually draw the features to the canvas.

This is a working standard - feedback and contributions are welcomed!

## Structure

For now, the schema is restrained to a simple case -  the annotation markup in a single image. The data is stored in a JSON structure: each property can be explored in detail below:

* [header](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#Header)
* [annotation](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#Annotation)
  * layers
    * [layer](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#Layer)
      * features
        * [feature](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#Feature)
          * [geometry](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#Geometry)
          * [properties](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#Properties)

### Header

Meta-data.

| Property    | Type    | Required | Details                                                                           |
|-------------|---------|----------|-----------------------------------------------------------------------------------|
|imageID      |`string` | false    | A unique SHA256 hash of the image data.                                           |
|schemaVersion|`number` | true     | A number indicating the schema version this document adheres to.                  |
|signature    |`string` | false    | Expert verification signature. A user can confirm the validity of this annotation data by combining the JSON with their private key to produce an RSA signature.|
|timestamp    |`number` | true     | Unix timestamp specifying when annotation file was created.                       |

### Annotation

The top level object annotation object.

| Property    | Type    | Required | Details                                                                           |
|-------------|---------|----------|-----------------------------------------------                                    |
|layers       |`array`  | true     | An array of [`layer`](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#Layer) objects.|
|name         |`string` | false    | A descriptive name for the annotation project.                                    |

### Layer

Often useful to separate different annotation features into groups that can be independently controlled in the view.

| Property   | Type    | Required | Details                                                                            |
|------------|---------|----------|------------------------------------------------------------------------------------|
|features    |`array`  | true     | An array of [`feature`](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#Feature) objects.|
|name        |`string` | false    | A descriptive name for the layer.                                                  |
|opacity     |`number` | false    | The opacity of the layer as a value between 0 and 1.                               |

### Coordinate

The most basic element: a single number representing a single dimension: `x` or `y` in pixels. It is a positive integer.

> **Note**: should we restrict ourselves to a positive integer number of pixels? Are there use cases where a certain number of decimal places are required? Or where negative values are required?

### Position

An array of coordinates in a specific order: `[x, y]`

|            | Type    | Required | Details                                                                            |
|------------|-------- |----------|------------------------------------------------------------------------------------|
|x           |`number` | true     | The distance, in pixels, between the position and the left border of the image.    |
|y           |`number` | true     | The distance, in pixels, between the position and the top border of the image.     |

### Geometry

Geometries are shapes. All simple geometries consist of a type and an array of coordinates.
There are six possible geometry types:

1. [Point](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#Point)
2. [MultiPoint](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#MultiPoint)
3. [Segement](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#Segement)
4. [LineString](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#LineString)
5. [MultiString](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#MultiString)
6. [Polygon](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#Polygon)
7. [MultiPolygon](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#MultiPolygon)

| Property   | Type    | Required | Details                                                                            |
|------------|-------- |----------|------------------------------------------------------------------------------------|
|type        |`string` | true     | Each geometry type has a different format for the array of coordinates.            |
|coordinates |`array`  | true     | The coordinates defining the geometry form.                                        |

#### Point

A single position forms the simplest geometry: a point.

| Property   | Type    | Required | Value         | Details                                                            |
|------------|---------|----------|---------------|--------------------------------------------------------------------|
|type        |`string` | true     | "Point"       |                                                                    |
|coordinates |`array`  | true     |               | A single Position; [x, y]                                          |

#### MultiPoint

An array of positions.

| Property   | Type    | Required | Value         | Details                                                            |
|------------|---------|----------|---------------|--------------------------------------------------------------------|
|type        |`string`| true      | "MultiPoint"  |                                                                    |
|coordinates |`array` | true      |               | An array of Positions; [[x1, y1], [x2, y2], ...]                   |

#### Segment

The Segment object represents the points of a LineString. It extends a simple point with **optional** incoming and outgoing handles. This enables easy drawing of smooth Bézier curves.

| Property   | Type    | Required | Value         | Details                                                            |
|------------|---------|----------|---------------|--------------------------------------------------------------------|
|type        |`string` | true     | "Segment"    |                                                                    |
|coordinates |`array`  | true     |               | An nested array of Positions; [anchor, handleIn, handleOut]  |

> NOTE: adding our own custom Geometry Type [explicitly goes against the geoJSON spec](https://tools.ietf.org/html/rfc7946#section-7). What's the best way to manage this? Is there a better way to include smooth curves in the schema without defying the specification? It seems unlikely that we'll be able comply with full geoJSON compatibility, is it a worthwhile aim?

#### LineString

A line requires at least two Segments to connect.

| Property   | Type    | Required | Value         | Details                                                            |
|------------|---------|----------|---------------|--------------------------------------------------------------------|
|type        |`string` | true     | "LineString"  |                                                                    |
|coordinates |`array`  | true     |               | An nested array of Segments;                                       |

A LineString can contain any arrangement of Segments, even if it’s self-crossing.

#### MultiString

| Property   | Type    | Required | Value         | Details                                                            |
|------------|---------|----------|---------------|--------------------------------------------------------------------|
|type        |`string`| true      | "MultiString" |                                                                    |
|coordinates |`array` | true      |               | An array of LineString coordinate arrays.                          |

#### Polygon

Polygons are more complex. They have an area, and you can also define insides and outsides. Insides can have holes.

| Property   | Type    | Required | Value         | Details                                                            |
|------------|---------|----------|---------------|--------------------------------------------------------------------|
|type        |`string`| true      | "Polygon"     |                                                                    |
|coordinates |`array` | true      |               | A nested array of LinearRings                                     |

Tom MacWright explains the Polygon coordinates as follows:
> The array of coordinates for Polygons is nested one more level than that for LineStrings:
>
> * Polygon
>   * LinearRing (exterior)
>     * Segments..
>   * LinearRing (interior)
>     * Segments...
>   * LinearRing (interior)
>     * Segments...
>
> For this reason, Polygons introduce a new term: the LinearRing. LinearRings are loops of Segments.
>
> LinearRings are either the exterior ring - Segments that form the outside edge of the Polygon and define which parts are filled - or interior rings, which define the parts of the Polygon are empty. There can only be one exterior ring, and it’s always the first one.
>
> There can be any number of interior rings, including zero. Zero interior rings just means that the polygon doesn’t have any holes.

The first coordinate is repeated at the end of each ring.

#### MultiPolygon

| Property   | Type    | Required | Value         | Details                                                            |
|------------|---------|----------|---------------|--------------------------------------------------------------------|
|type        |`string` | true     | "MultiPolygon"|                                                                    |
|coordinates |`array`  | true     |               | An array of Polygon coordinate arrays.                             |

> NOTE: we have omitted GeometryCollections as defined in the geoJSON spec. [An Appendix to the spec raises the issue of interoperability](https://tools.ietf.org/html/rfc7946#appendix-B.2):
>
> > Interoperability concerns of GeometryCollections are noted. These objects should be used sparingly (see Section 3.1.8).
>
> As we have Layers they do not appear to be necessary for this schema.

### Feature

Geometries are shapes and nothing more. Most important annotations also have an identity and attributes.

Features are a combination of geometry and properties.

| Property   | Type    | Required | Value         | Details                                                            |
|------------|---------|----------|---------------|--------------------------------------------------------------------|
|type        |`string` | true     | "Feature"     |                                                                    |
|geometry    |`object` | true     |               | The geometry object associated with this feature.                  |
|id          |`string` | false    |               | A unique identifier for the feature.                               |
|properties  |`object` | true     |               | The properties associated with this feature.                       |

#### Properties

Some common useful properties:

| Property   | Type    | Required | Details                                                                            |
|------------|---------|----------|------------------------------------------------------------------------------------|
|class       |`string` | false    | The class assigned to the feature.                                                 |
|description |`string` | false    | A description to show when this feature is clicked or hovered over.                |
|fillColor   |`string` | false    | Hex color; #RRGGBBAA                                                               |
|modelID     |`string` | false    | A unique hash (of model architecture/weights) that identifies the model that generated this feature.|
|strokeColor |`string` | false    | Hex color; #RRGGBBAA                                                               |
|title       |`string` | false    | A title to show when this feature is clicked or hovered over.                      |
|validations |`array`  | false    | An array of [`validation`](https://github.com/alanaberdeen/AIDA/wiki/Annotation-Schema-v0.2#Validation) objects.|

### Validation

The validation object describes an expert validation for an annotation feature.

| Property   | Type    | Required | Details                                                                            |
|------------|---------|----------|------------------------------------------------------------------------------------|
|class       |`string` | true     | The class label assigned by the validator.                                         |
|decisionTime|`string` | true     | The time taken to make the validation in ms.                                       |
|signature   |`string` | true     | An RSA signature that combines the validators public-key and the properties of feature to generate a unique authentic hash.|
|timestamp   |`string` | true     | The Unix timestamp at validation time.                                             |
|validatorID |`string` | true     | A unique identifier for the validator (often the validators public-key.)          |
