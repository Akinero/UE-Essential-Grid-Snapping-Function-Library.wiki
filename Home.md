# Essential Grid Snapping Function Library
## Overview
The Unreal Engine **'Essential Grid Snapping Function Library'** plugin is an essential collection of Blueprint nodes and C++ functions designed to enhance grid-based development workflows in Unreal Engine. All grid snapping functions are efficient, intuitive, and work on both square and hexagonal axis-aligned grids.
### Blueprint Nodes
#### Snap Float To Grid ####
Gets a copy of this (float) value snapped to a grid with a specified cell size an an optional offset. If _GridSize_ is approximately 0, value is returned.

**Function Signature**
`static double SnapFloatToGrid(const double Value, const float GridOffset, const float CellSize);`