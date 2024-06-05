# Grid Snapping Blueprint Library Documentation
The Unreal Engine **'Essential Grid Snapping Function Library'** plugin is an essential collection of Blueprint nodes and C++ functions designed to enhance grid-based development workflows in Unreal Engine. All grid snapping functions are efficient, intuitive, and work on both square and hexagonal axis-aligned grids.
## Snap Float To Grid
Target is Grid Snapping Blueprint Library.

Gets a copy of this (float) value snapped to a grid with a specified cell size and grid offset. If `Grid Size` is approximately 0, value is returned.  

![Screenshot 2024-06-03 222820](https://github.com/Akinero/UE-Essential-Grid-Snapping-Function-Library/assets/47267238/95c96209-f652-4a8e-af96-a38d6d47cdb9)
#### Inputs
* `double` **Value** — The value you want to snap to the grid.
* `float` **Grid Offset** — The offset of the grid origin from the world origin. Allows you to shift the entire grid.
* `float` **Cell Size** — The size of each cell in the grid. This defines the spacing between the grid points.
#### Outputs
* `double` **Return Value** — A copy of the Value, adjusted to the nearest grid point considering the `Cell Size` and `Grid Offset`.

## Snap Vector To Grid
Target is Grid Snapping Blueprint Library.

Gets a copy of this vector snapped to an axis-aligned grid with a specified cell size and an optional offset. If `Cell Size `is approximately 0, `Location` is returned (per vector component).

![Screenshot 2024-06-03 231923](https://github.com/Akinero/UE-Essential-Grid-Snapping-Function-Library/assets/47267238/d5a4ee89-e1a2-497d-ae4d-e58d36041882)
#### Inputs
* `Vector` **Location** — The vector to snap to the grid.
* `Vector` **Grid Offset** — The offset of the grid origin from the world origin. Allows you to shift the entire grid.
* `Vector` **Cell Size** — The size of each cell in the grid. This defines the spacing between the grid points.
#### Outputs ####
* `Vector` **Return Value** — A copy of the vector snapped to the grid.

## Snap Vector To Hex Grid
Target is Grid Snapping Blueprint Library.

Gets a copy of this vector snapped to an axis-aligned hex grid with a specified cell size and an optional offset. If `Cell Size `is approximately 0, `Location` is returned (per vector component).

![Screenshot 2024-06-03 235633](https://github.com/Akinero/UE-Essential-Grid-Snapping-Function-Library/assets/47267238/746c5527-4cd0-42ba-bd51-134034f34cbe)
#### Inputs
* `Vector` **Location** — The vector to snap to the grid.
* `Vector` **Grid Offset** — The offset of the grid origin from the world origin. Allows you to shift the entire grid.
* `float` **Hex Radius** — The distance between the center of the hexagon and any of its vertices. Also equal to the length of any of its side(s).
* `float` **Hex Height** — The height of the hexagon.
* `EHexOrientation` Hex Orientation — The orientation of the hexagon (horizontal/point-topped or vertical/flat-topped).
#### Outputs
* `Vector` **Return Value** — A copy of the vector snapped to the hex grid.

## Snap Float To Grid In Place ###
Target is Grid Snapping Blueprint Library.

Snaps a given float to a grid with a specified cell size and an optional offset. Modifies the input float by reference .

![Screenshot 2024-06-04 000851](https://github.com/Akinero/UE-Essential-Grid-Snapping-Function-Library/assets/47267238/01b7cffd-b40d-4095-9af6-9a2308b6a4c3)
#### Inputs
* `double (by ref)` **Value** — A reference to the float you want to snap to the grid.
* `float` **Grid Offset** — The offset of the grid origin from the world origin. Allows you to shift the entire grid.
* `float` **Cell Size** — The size of each cell in the grid. This defines the spacing between the grid points.

## Snap Vector To Grid In Place
Target is Grid Snapping Blueprint Library.

Snaps a given vector to an axis-aligned grid with a specified cell size and an optional offset. More efficient than the pure version since it avoids making a copy of the input vector and just modifies the input vector by reference.

![Screenshot 2024-06-04 001928](https://github.com/Akinero/UE-Essential-Grid-Snapping-Function-Library/assets/47267238/36f73c29-b78a-4486-a8f4-28e99ce5807e)
#### Inputs
* `Vector (by ref)` **Location** — The vector to snap to the grid.
* `Vector` **Grid Offset** — The offset of the grid origin from the world origin. Allows you to shift the entire grid.
* `Vector` **Cell Size** — The size of each cell in the grid. This defines the spacing between the grid points.

## Snap Vector To Hex Grid In Place
Target is Grid Snapping Blueprint Library.

Snaps a given vector to an axis-aligned hex grid with a specified hex size and an optional offset. More efficient than the pure version since it avoids making a copy of the input vector and just modifies the input vector by reference.

![Screenshot 2024-06-04 004815](https://github.com/Akinero/UE-Essential-Grid-Snapping-Function-Library/assets/47267238/de9dc25c-0d91-4235-8693-a798a9d87c89)

#### Inputs
* `Vector (by ref)` **Location** — The vector to snap to the hex grid.
* `Vector` **Grid Offset** — The offset of the grid origin from the world origin. Allows you to shift the entire grid.
* `float` **Hex Radius** — The distance between the center of the hexagon and any of its vertices. Also equal to the length of any of its side(s).
* `float` **Hex Height** — The height of the hexagon.
* `EHexOrientation` Hex Orientation — The orientation of the hexagon (horizontal/point-topped or vertical/flat-topped).

## Is Point In Hex ##
Target is Grid Snapping Blueprint Library

Determines whether a given point is inside a hexagon with the specified origin, radius, and height. If the height is 0, the hexagon will be considered to have infinite Z bounds.

![Screenshot 2024-06-04 010456](https://github.com/Akinero/UE-Essential-Grid-Snapping-Function-Library/assets/47267238/b1f419b5-ad80-42bf-b810-c1a3b2169069)

#### Inputs
* `Vector` **Point** — The point to check.
* `Vector` **Hex Origin** — The origin (center) of the hexagon.
* `float` **Hex Radius** — The distance between the center of the hexagon and any of its vertices. Also equal to the length of any of its side(s).
* `float` **Hex Height** — The height of the hexagon.
* `EHexOrientation` Hex Orientation — The orientation of the hexagon (horizontal/point-topped or vertical/flat-topped).

#### Outputs
* `bool` **Return Value** — True if the point is inside the hexagon.