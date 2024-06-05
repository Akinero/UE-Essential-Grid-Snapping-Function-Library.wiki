# FGridSnapUtils Documentation
To access the C++ functions in your project you must add the GridSnappingFunctionLibrary module name to your projects public or private dependency module list in the Build.cs file. Then include "SupercriticalUtils/GridSnapUtils.h" in the relevant header file(s).

This assumes that you have the **Essential Grid Snapping Function Library** plugin already installed correctly for your Unreal Engine version.
## SnapToGrid (double, float, float)
This function takes a floating-point value and snaps it to a grid with the specified cell size and grid offset. If `GridSize` is approximately 0, the `Value` is returned as is.
#### Declaration
```cpp
double SnapToGrid(const double Value, const float GridSize, const float GridOffset = 0.f);
```
#### Signature
```cpp
FGridSnapUtils::SnapToGrid(const double Value, const float GridSize, const float GridOffset);
```
#### Parameters
```cpp
const double Value;
const float GridSize;
const float GridOffset;
```
#### Returns `double`

***

## SnapToGrid (FVector&, FVector&, FVector&)
#### Declaration
```cpp
FVector& SnapToGrid(FVector& Vector, const FVector& GridSize, const FVector& GridOffset = FVector::ZeroVector);
```
#### Signature
```cpp
FGridSnapUtils::SnapToGrid(FVector& Vector, const FVector& GridSize, const FVector& GridOffset);
```
#### Parameters
```cpp
FVector& Vector;
const FVector& GridSize;
const FVector& GridOffset;
```
#### Returns `FVector&`
A reference to the input vector.

***

## IsPointInHex_Horiz(FVector&, FVector&, FVector&, float, float);
#### Declaration
```cpp
static bool IsPointInHex_Horiz(const FVector& Point, const FVector& HexOrigin, float HexRadius, const float HexHalfHeight = 0);
```
#### Signature
```cpp
FGridSnapUtils::IsPointInHex_Horiz(const FVector& Point, const FVector& HexOrigin, float HexRadius, const float HexHalfHeight)
```
#### Parameters
```cpp
const FVector& Point;
const FVector& HexOrigin;
float HexRadius;
const float HexHalfHeight;
```
#### Returns `bool`

***

## IsPointInHex_Vert(FVector&, FVector&, FVector&, float, float);
#### Declaration
```cpp
static bool IsPointInHex_Vert(const FVector& Point, const FVector& HexOrigin, float HexRadius, const float HexHalfHeight = 0);
```
#### Signature
```cpp
FGridSnapUtils::IsPointInHex_Vert(const FVector& Point, const FVector& HexOrigin, float HexRadius, const float HexHalfHeight)
```
#### Parameters
```cpp
const FVector& Point;
const FVector& HexOrigin;
float HexRadius;
const float HexHalfHeight;
```
#### Returns `bool`

***

## SnapToHexGrid_Horiz(FVector&, float, float, FVector&);
#### Declaration
```cpp
static FVector& SnapToHexGrid_Horiz(FVector& Vector, float HexRadius, const float HexHeight, const FVector& GridOffset = FVector::ZeroVector);
```
#### Signature
```cpp
FGridSnapUtils::SnapToHexGrid_Horiz(FVector& Vector, float HexRadius, const float HexHeight, const FVector& GridOffset)
```
#### Parameters
```cpp
const FVector& Vector;
float HexRadius;
const float HexHeight;
const FVector& GridOffset;
```
#### Returns `FVector&`
A reference to the snapped input vector.

***

## SnapToHexGrid_Vert(FVector&, float, float, FVector&);
#### Declaration
```cpp
static FVector& SnapToHexGrid_Vert(FVector& Vector, float HexRadius, const float HexHeight, const FVector& GridOffset = FVector::ZeroVector);
```
#### Signature
```cpp
FGridSnapUtils::SnapToHexGrid_Vert(FVector& Vector, float HexRadius, const float HexHeight, const FVector& GridOffset)
```
#### Parameters
```cpp
const FVector& Vector;
float HexRadius;
const float HexHeight;
const FVector& GridOffset;
```
#### Returns `FVector&`
A reference to the snapped input vector.