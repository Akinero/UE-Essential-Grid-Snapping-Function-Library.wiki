# Overview
The Unreal Engine **'Essential Grid Snapping Function Library'** plugin is an essential collection of Blueprint nodes and C++ functions designed to enhance grid-based development workflows in Unreal Engine. All grid snapping functions are efficient, intuitive, and work on both square and hexagonal axis-aligned grids.
## Blueprint Nodes
### Snap Float To Grid ####
Target is Grid Snapping Blueprint Library.

Gets a copy of this (float) value snapped to a grid with a specified cell size and grid offset. If `Grid Size` is approximately 0, value is returned.  

![Screenshot 2024-06-03 222820](https://github.com/Akinero/UE-Essential-Grid-Snapping-Function-Library/assets/47267238/95c96209-f652-4a8e-af96-a38d6d47cdb9)
#### Inputs ####
* `double` **Value** — The value you want to snap to the grid.
* `float` **Grid Offset** — The offset of the grid origin from the world origin. This allows you to shift the entire grid.
* `float` **Cell Size** — The size of each cell in the grid. This defines the spacing between the snapped points. If `Cell Size` is approximately 0, the function will return the original Value.
#### Outputs ####
* `double` **Return Value** — A copy of the Value, adjusted to the nearest grid point considering the `Cell Size` and `Grid Offset`.

### Snap Vector To Grid ###
Target is Grid Snapping Blueprint Library.

Gets a copy of this vector snapped to an axis-aligned grid with a specified cell size and an optional offset.  

![Screenshot 2024-06-03 231923](https://github.com/Akinero/UE-Essential-Grid-Snapping-Function-Library/assets/47267238/d5a4ee89-e1a2-497d-ae4d-e58d36041882)
#### Inputs ####
*
*
*
#### Outputs ####
*