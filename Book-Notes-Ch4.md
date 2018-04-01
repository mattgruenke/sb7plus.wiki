# Chapter 4: Math for 3D Graphics

## OpenGL Coordinate Spaces (Pg. 71)

### Model
* local coordinate system of model geometry

### World
* positions all objects relative to a single origin and scale
* typically used for lighting and physics

### View
* camera/eye coordinates representing the observer's pose
* x is right; y is up; and z points out of the screen
* screen is at z=0
* default coordinate system of OpenGL

### Clip
* homogeneous coordinate space
* written by vertex shaders as gl_Position

### Normalized Device
* 3D coordinate produced from dividing clip space coordinates by w.
* visible region is defined as x,y ∈ [-1.0, 1.0] and z ∈ [0.0, 1.0]

### Window
* viewport transform converts to window pixel coordinates


[Next](Book-Notes-Ch5)
