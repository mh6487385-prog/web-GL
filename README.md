# Interactive 2D Graphics with Transformations - WebGL Implementation

## Project Overview
This project implements an interactive 2D graphics demo using WebGL with support for matrix-based transformations and keyboard interaction.

## Features Implemented

### (a) Rendering 2D Shapes ✓ (5 marks)
- **Cyan Rectangle**: Static rectangle positioned at the center of the canvas
- **Red Triangle**: Dynamic triangle that responds to transformations
- Both shapes are clearly visible and correctly positioned on screen
- Shapes are rendered using proper WebGL buffers and element arrays

### (b) Matrix Transformations ✓ (9 marks)
Implemented custom matrix mathematics (NO built-in shortcuts):
- **Translation**: +100px horizontal, +50px vertical
- **Rotation**: 45° about the shape's center (π/4 radians)
- **Scale**: 1.5× uniform scaling

**Transformation Composition:**
The transformations are applied as a single composed matrix using proper matrix multiplication:
```
Final Transform = Translation × Rotation × Scale
```

Matrix values are displayed in real-time in the UI showing the composition results.

### (c) Keyboard Interaction ✓ (6 marks)
- **T Key**: Apply translation (+100px, +50px)
- **R Key**: Apply rotation (45°)
- **S Key**: Apply scale (1.5×)
- **C Key**: Apply all three transformations as composed matrix
- **Space**: Reset all transformations

Each keystroke visibly updates the triangle on screen.

## Technical Implementation

### Matrix Mathematics
Custom `Matrix` class provides:
- Identity matrix initialization
- Translation matrix creation
- Rotation matrix (Z-axis rotation)
- Scale matrix creation
- Orthographic projection for 2D
- Full 4×4 matrix multiplication

### WebGL Pipeline
- **Vertex Shader**: Transforms vertices using transformation and projection matrices
- **Fragment Shader**: Simple flat color output
- **Buffers**: Separate VAOs for rectangle and triangle geometry
- **Projection**: Orthographic projection converting screen coordinates to normalized device coordinates

### Real-time Updates
- Status display showing current transformation values
- Live matrix display showing computed transformation matrix
- Immediate visual feedback for all transformations

## File Structure
```
WebGL-2D-Graphics/
├── index.html (Main WebGL application - 386 lines)
└── README.md (This file)
```

## How to Use

1. Open `index.html` in a modern web browser
2. Use keyboard shortcuts:
   - **T** for translate
   - **R** for rotate  
   - **S** for scale
   - **C** for composed transformation
   - **Spacebar** to reset

3. Alternatively, click the buttons on the UI

## Screenshot Descriptions

### Screenshot 1 - Initial Scene
- Cyan rectangle at center (static)
- Red triangle at center (ready for transformation)
- All transformations at default (0,0,0°,1.0×)

### Screenshot 2 - After Translate + Rotate + Scale
- Triangle has been translated +100px right, +50px down
- Triangle rotated 45° around its center
- Triangle scaled to 1.5× its original size
- Status shows: Translate: (100, 50) | Rotate: 45.0° | Scale: 1.50×

### Screenshot 3 - Keyboard Interaction Demo
- Shows live transformation with matrix values updated
- Demonstrates real-time response to keyboard input

## Browser Requirements
- WebGL capable browser (Chrome, Firefox, Edge, Safari)
- No external dependencies required
- All graphics computed on GPU via WebGL shaders

## Matrix Details

### Transformation Matrix at Final State
After applying translate (100, 50), rotate (45°), and scale (1.5×):

```
Rotation component (45°):
cos(45°) = sin(45°) ≈ 0.707
Matrix includes: [0.707×1.5, -0.707×1.5, ...]

Translation component:
[1, 0, 100]
[0, 1, 50]
```

The composed matrix properly accounts for scale, rotation, and translation in that order.

---
**Submission Contents:**
- ✓ Source code (index.html)
- ✓ 3 Screenshots (initial scene, after composed transform, after keyboard interaction)
- ✓ README documentation
