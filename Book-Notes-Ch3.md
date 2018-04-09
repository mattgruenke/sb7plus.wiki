# Chapter 3: Following the Pipeline

## Vertex Attributes
[See Chapter 5 notes](Book-Notes-Ch5)

## Interface Blocks
[See Chapter 5 notes](Book-Notes-Ch5)

## The OpenGL Pipeline
See page 6, for simplified diagram.

### Vertex Fetch
* fixed-function
* fills vertex shader variables with `in` storage qualifier (i.e. vertex attributes)

### Vertex Shader (Pg. 28)
* programmable
* first & only required programmable stage

### Tessellation Control Shader (Pg. 33)
* programmable
* invoked along groups of control points, potentially outputting a different number than input
* Also, sets tessellation factor, affecting the tessellation engine.  Can discard entire patches with factor=0.

### Tesellation Engine (Pg. 35)
* fixed-function
* subdivides patches output by tessellation control shader.

### Tesselation Evaluation Shader (Pg. 35)
* programmable
* processes each vertex output by the tessellation engine
* has access to patch-level data, output by control shader

### Geometry Shader (Pg. 37)
* programmable
* processes each primitive output by vertex and tessellation stages
* only stage that can increase or decrease # of primitives, directly
* can also output primitives of different type than input

### Fragment Shader (Pg. 43)
* programmable
* computes color of primitives in screen-space (window coordinates)
* parameters are automatically interpolated

### Framebuffer (Pg. 47)
* fixed-function
* combines fragment shader output into rendered images
* Includes scissor test, stencil test, depth test, and blending.
* By default, z values go from 0 (closest) to 1 (farthest).

## Compute Shaders (Pg. 48)
* programmable (obviously)
* run independently of graphics pipeline
* operate on _work items_, which are organized into _local work groups_
* results are written to memory, rather than directly fed to other processing stages

[Next](Book-Notes-Ch4)