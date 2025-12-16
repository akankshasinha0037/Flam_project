Project overview:

This project implements an interactive cubic Bézier “rope” using HTML Canvas and plain JavaScript. It visualizes the curve, its control points, and tangent vectors, and makes the rope react smoothly to mouse movement via a simple spring–damping model.
This visualization draws a cubic Bézier curve with four control points P0,P1,P2,P3P0,P1,P2,P3 and updates the dynamic control points in real time based on user input. The rope behaves like a soft, springy segment anchored at its endpoints while following the mouse.
Technology: HTML5 Canvas + vanilla JavaScript (no external libraries).
Interaction: Mouse movement controls the rope’s “bend” by changing target positions for the inner control points.

Math model:

The curve is defined by the standard cubic Bézier formula
B(t)=(1−t)3P0+3(1−t)2tP1+3(1−t)t2P2+t3P3B(t)=(1−t)3P0+3(1−t)2tP1+3(1−t)t2P2+t3P3 for t∈[0,1]t∈[0,1].
The code samples the curve at small increments (for example, t=0,0.01,0.02,…,1t=0,0.01,0.02,…,1) to approximate a smooth path when rendering with line segments.
The tangent vector is computed using the analytical derivative
B′(t)=3(1−t)2(P1−P0)+6(1−t)t(P2−P1)+3t2(P3−P2)B′(t)=3(1−t)2(P1−P0)+6(1−t)t(P2−P1)+3t2(P3−P2).
These tangent vectors are normalized and scaled to a fixed length, then drawn as short line segments centered at several points along the curve.

Physics model:

The two inner control points P1P1 and P2P2 are modeled as masses attached to moving targets via independent spring–damper systems.
For each dynamic point, the acceleration is given by
a=(−k(p−r)−cv)/ma=(−k(p−r)−cv)/m,
where kk is spring stiffness, cc is damping, pp is current position, rr is the target position, and vv is velocity.
The implementation uses explicit Euler integration per frame: velocity is updated from acceleration, then position is updated from velocity using the actual frame time delta. This produces a smooth, slightly bouncy motion that stabilizes due to damping.
Input and interaction design
Mouse position is treated as the “bend center” of the rope. The code computes a vector along the fixed line from P0P0 to P3P3 and its perpendicular, then places the target positions for P1P1 and P2P2 at fixed parametric locations (for example, 0.3 and 0.7 along the segment) offset along the perpendicular direction.
The amount of offset (“bend”) is proportional to how far the mouse is from the vertical midline of the screen, making the rope bow more as the user drags away.
When the mouse moves, only the target positions change instantly; the actual control points follow over time due to the spring physics. This separation between target and actual position is what creates the rope-like lag and overshoot.
Rendering and structure
Each frame, the program clears the canvas, draws the fixed straight segment between P0P0 and P3P3, then renders the sampled Bézier curve and its tangent lines.
Control points are drawn as colored circles (one color for fixed endpoints and another for dynamic points), and the spring targets are drawn as small hollow circles for debugging and visual clarity.

The code is organized into logical sections:

Configuration: canvas setup, constants, and global state
Control points: positions, velocities, and targets for P0P0–P3P3
Input: mouse event handlers and target update logic
Math: Bézier point and tangent computation functions
Physics: spring–damper integration function
Rendering: functions to draw the curve, tangents, and control points, plus the main animation loop
Animation uses requestAnimationFrame to synchronize updates with the display refresh rate and achieve smooth rendering in modern browsers.
