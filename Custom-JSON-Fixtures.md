## Overview

Custom lighting fixtures that cannot be simply represented as a strip, arc, or grid can be defined in custom fixture files. These JSON-formatted files should be placed in the `Fixtures` folder with the `.lxf` file suffix.

Here is example syntax indicating all possible fields. Fields are described in greater detail below.

```json
{
  "label": "Custom",

  "modelKeys": [ "custom", "another" ],

  "parameters": {
    "intParam": {
      "type": "int", "default": 0, "min": 0, "max": 100,
      "label": "Int Param",
      "description": "Example integer parameter"
    },
    "floatParam": {
      "type": "float", "default": 0.5,
      "label": "Float Param",
      "description": "Example float parameter"
    },
    "stringParam": {
      "type": "string", "default": "text",
      "label": "String Param",
      "description": "Example string parameter"
    },
    "boolParam": {
      "type": "boolean", "default": false,
      "label": "Bool Param",
      "description": "Example boolean parameter"
    }
  },

  "points": [
    { "x": 0, "y":0, "z": 0 }
  ],

  "strips": [
    {
      "x": 0, "y": 0, "z": 0, "numPoints": 40, "spacing": 10,
      "yaw": 45, "pitch": 45, "roll": 45
    },
    {
      "x": 0, "y": 0, "z": 0, "numPoints": 50, "spacing": 20,
      "direction": { "x": 1, "y": -1, "z": 0.5 }
    }
  ],

  "arcs": [
    {
      "x": 0, "y": 0, "z": 0,
      "mode": "center", "radius": 100, "degrees": 90,
      "yaw": 0, "pitch": 0, "roll": 0
    },
    {
      "x": 0, "y": 0, "z": 0,
      "mode": "origin", "radius": 100, "degrees": 90,
      "direction": { "x": 3, "y": 1, "z": -1 }
    },
    {
      "x": 0, "y": 0, "z": 0,
      "mode": "origin", "radius": 100, "degrees": 90,
      "normal": { "x": 3, "y": 1, "z": -1 }
    }
  ],

  "children": [
  ],

  "outputs": [
    {}
  ]
}
```
## Top-Level

* `label` - this optional string field supplies a default label that will be displayed for any new instantiation of this fixture type

* `modelKeys` - an optional array of string identifiers that can be used to query this type of fixture in the LXModel hierarchy.

* `modelKey` - an optional single string identifier, same as `modelKeys` but one string value instead of an array

## Parameters

Under the optional `parameters` field, variables can be defined. The `parameters` field must hold a dictionary. The keys are the names of parameters which can be later substituted. The UI will automatically display controls for modifying the values of these parameters, and their values can be used in variable substitutions for other values in the JSON file, or a child JSON file.

### Fields

* `type`: required, one of `int`,`float`,`boolean`,`string`
* `default`: required, a default value for the parameter, must be of correct type
* `label`: optional, a human-readable label for the parameter in the UI (if not supplied, the JSON key is used)
* `description`: optional, a description of the functionality of this parameter that the UI will show on hover
* `min`: optional, for integer parameters only, a minimum value
* `max`: optional, for integer parameters only, a maximum value

### Substitutions

The keys in this JSON dictionary can be referenced via the syntax `"${varKey}"`, where `varKey` is the key for this parameter in the JSON dictionary. The substitution must appear inside a quote-encapsulated string. Keys must only be alphanumeric.

Basic mathematical operators `+`,`-`,`*`,`/` are available to form simple expressions for integer and floating point values.

## Geometry

### Points

The `points` field holds an array of individual points that are part of this fixture, if it has any. Each point has the following fields:

* `x`: float X-coordinate of the point
* `y`: float Y-coordinate of the point
* `z`: float Z-coordinate of the point

### Strips

The `strips` field holds an array of strips that are part of this fixture. Each strip has the following fields:

* `x`: float X-coordinate of the start of the strip
* `y`: float Y-coordinate of the start of the strip
* `z`: float Z-coordinate of the start of the strip
* `numPoints`: integer number of points in the strip
* `spacing`: float spacing between points in the strip
* `modelKey`/`modelKeys`: optional string identifier keys for this strip
* `meta`: an optional JSON dictionary of string key-value pairs passed to the model
* `output`/`outputs`: optional outputs may be specified here

The orientation of the strip may be specified in one of two ways.

* `direction`: a JSON dictionary with fields `x`,`y`,`z` that specify the direction (not the spacing) of the strip

Alternatively, the strip may be rotated in space geometrically:

* `yaw`: Rotation about the vertical axis in degrees
* `pitch`: Rotation about the horizontal axis in degrees
* `roll`: Rotation about the depth axis in degrees

### Arcs

The `arcs` field holds an array of arcs that are part of this fixture. Each arc has the following fields:

* `x`: float X-coordinate of the start of the strip
* `y`: float Y-coordinate of the start of the strip
* `z`: float Z-coordinate of the start of the strip
* `mode`: one of `center` or `origin` which specifies whether the given position is the center of the arc, or its first point
* `numPoints`: integer number of points in the arc
* `degrees`: float number of degrees the arc rotates around
* `modelKey`/`modelKeys`: optional string identifier keys for this arc
* `meta`: an optional JSON dictionary of string key-value pairs passed to the model
* `output`/`outputs`: optional outputs may be specified here

The orientation of the arc may be specified in one of three ways.

* `normal`: a JSON dictionary with fields `x`,`y`,`z` that specifies the direction of a normal vector around which the arc rotates
* `direction`: a JSON dictionary with fields `x`,`y`,`z` that specifies the direction of a tangent line at the arc's origin

Alternatively, the arc may be rotated in space geometrically, similar to a strip:

* `yaw`: Rotation about the vertical axis in degrees
* `pitch`: Rotation about the horizontal axis in degrees
* `roll`: Rotation about the depth axis in degrees

### Children

Under the `children` field, a JSON fixture may contain and reference an array of other child JSON fixtures. Each of these child objects is a JSON dictionary with the following fields.

* `type`: string which refers to the name of the child `.lxf` file
  * e.g. `"child"` would be used to reference `Fixtures/child.lxf`
  * e.g. `"subdir/child"` would be used to reference `Fixtures/subdir/child.lxf`
* `x`: float X-coordinate of the child
* `y`: float Y-coordinate of the child
* `z`: float Z-coordinate of the child
* `yaw`: Rotation about the vertical axis in degrees
* `pitch`: Rotation about the horizontal axis in degrees
* `roll`: Rotation about the depth axis in degrees
* `scale`: Optional float to scale the whole child fixture by some factor
* `modelKey`/`modelKeys`: optional string identifier keys for this arc
* `meta`: an optional JSON dictionary of string key-value pairs passed to the model
* `output`/`outputs`: optional outputs may be specified here

If the child fixture defines any custom parameters, those values may be specified directly on the child JSON dictionary.

## Outputs



## Meta Data


