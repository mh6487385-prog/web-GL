# Matrix Mathematics Implementation Details

## 4×4 Transformation Matrices in 2D

All transformations are represented as 4×4 matrices for use in WebGL (which operates in homogeneous coordinates).

### 1. Translation Matrix
```
Translation by (tx, ty):

[1,  0,  0,  0]
[0,  1,  0,  0]
[0,  0,  1,  0]
[tx, ty, 0,  1]

In this project: tx = 100, ty = 50
```

### 2. Rotation Matrix (Z-axis)
```
Rotation by angle θ (counterclockwise):

[cos(θ),  sin(θ),  0,  0]
[-sin(θ), cos(θ),  0,  0]
[0,       0,       1,  0]
[0,       0,       0,  1]

In this project: θ = 45° = π/4 radians
cos(45°) ≈ 0.7071
sin(45°) ≈ 0.7071
```

### 3. Scale Matrix
```
Scale by (sx, sy):

[sx,  0,  0,  0]
[0,  sy,  0,  0]
[0,   0,  1,  0]
[0,   0,  0,  1]

In this project: sx = 1.5, sy = 1.5
```

### 4. Orthographic Projection Matrix
```
For 2D rendering:
[2/(right-left),      0,      0,  0]
[0,      2/(top-bottom),      0,  0]
[0,               0,  -2/(far-near),  0]
[-(right+left)/(right-left), -(top+bottom)/(top-bottom), -(far+near)/(far-near), 1]

Converts from screen coordinates [0, width] and [0, height] to normalized device coordinates [-1, 1]
```

## Composed Transformation

The order of matrix multiplication (left to right application):
```
Final Position = Projection × (Translation × Rotation × Scale) × Original Position
```

This ensures:
1. **First**: Scale is applied (enlarges/shrinks the shape)
2. **Then**: Rotation is applied (rotates around origin)
3. **Finally**: Translation is applied (moves the shape)

### Example Calculation
With values used in the demo:

**Scale Matrix (1.5×):**
```
[1.5,  0,    0, 0]
[0,   1.5,   0, 0]
[0,    0,    1, 0]
[0,    0,    0, 1]
```

**Rotation Matrix (45°):**
```
[0.7071,  0.7071,  0, 0]
[-0.7071, 0.7071,  0, 0]
[0,       0,       1, 0]
[0,       0,       0, 1]
```

**Translation Matrix (+100, +50):**
```
[1,   0,   0, 0]
[0,   1,   0, 0]
[0,   0,   1, 0]
[100, 50,  0, 1]
```

**Result of Rotation × Scale:**
```
[0.7071×1.5,  0.7071×1.5,  0, 0]     [1.0607,  1.0607,  0, 0]
[-0.7071×1.5, 0.7071×1.5,  0, 0]  =  [-1.0607, 1.0607,  0, 0]
[0,           0,           1, 0]     [0,       0,       1, 0]
[0,           0,           0, 1]     [0,       0,       0, 1]
```

**Final Result (Translation × (Rotation × Scale)):**
```
[1.0607,  1.0607,  0, 0]
[-1.0607, 1.0607,  0, 0]
[0,       0,       1, 0]
[100,     50,      0, 1]
```

## Key Implementation Details

1. **No Built-in Shortcuts**: All matrices are manually constructed using proper mathematical formulas
2. **Matrix Multiplication**: Full 4×4 × 4×4 multiplication performed row-by-column dot product
3. **Homogeneous Coordinates**: All 2D points represented as (x, y, 0, 1) in 4D
4. **Proper Composition**: Transformations applied in correct mathematical order
5. **Live Updates**: Matrix displayed in real-time as transformations are applied

## Mathematical Validation

The implementation correctly demonstrates:
- **Translation**: x' = x + tx, y' = y + ty
- **Rotation**: x' = x·cos(θ) - y·sin(θ), y' = x·sin(θ) + y·cos(θ)
- **Scale**: x' = x·sx, y' = y·sy
- **Composition**: Proper chaining of transformation matrices

All matrix operations follow the standard linear algebra definitions for 2D affine transformations.
