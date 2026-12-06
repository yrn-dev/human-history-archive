# Differentiation and the Derivation of Velocities

In the study of mathematical analysis and physical systems, differentiation serves as a primary process for measuring the rate of growth of a continuous function. By comparing the increment of a function with the increment of its variable, the differential coefficient—also known as the first derived function—can be established.

## Mathematical Foundations of Differentiation
The differentiation of a continuous function is defined by the expression $[f](a + h) - [f](a) / h$, which represents a function of $h$, denoted as $[\phi](h)$. For a function to be considered "differentiable" at a point $a$, four specific limits (known as the "four derivates" after Dini) must exist: the progressive differential coefficient and the regressive differential coefficient. When all four of these limits are equal, the function is differentiable at that point, and the result is denoted as $d[f](x)/dx$ or $[f]'(x)$.

While a function with a finite differential coefficient at all points of an interval is continuous throughout that interval, the reverse is not always true; a function may be continuous without being differentiable. This distinction was highlighted by G.F.B. Riemann, following an unsuccessful attempt by Ampere to prove that every continuous function must be differentiable.

## Application to Orbital Mechanics
In the analytic process of determining planetary motion, specific data known as the elements of the orbit appear as arbitrary constants introduced through integration. In systems involving two differential equations of the second order, four such constants (represented as $a, b, c,$ and $d$) are utilized.

The result of this integration provides the coordinates $x$ and $y$ as functions of these four constants and time ($t$):
*   $x = f_1(a, b, c, d, t)$
*   $y = f_2(a, b, c, d, t)$

From these functions, the velocities can be derived by differentiation as to $t$. This process yields the differential coefficients:
*   $dx/dt = f'_1(a, b, c, d, t) = x'$
*   $dy/dt = f'_2(a, b, c, d, t) = y'$

The symbols $x'$ and $y'$ are used for brevity to represent these velocities. These derivatives express the speed, direction of motion, and position of the planet at any given moment.

## Fluid Dynamics and Lubrication
Differentiation is also applied to the equilibrium of lubricants. The differential equations for a viscous fluid in steady motion are subject to specific conditions to be applicable to lubrication:
1.  The velocity must remain below the critical value.
2.  The velocity of the fluid at the surfaces must be equal to the velocity of the solid.
3.  The film thickness must be small relative to the radii of curvature and lateral dimensions of the surfaces.

Under these conditions, terms involving $[\rho]$ are neglected, and the analysis is further simplified by treating $[\mu]$ as a constant and omitting terms related to compressibility. Evidence indicates that as long as the fluid has finite thickness, there is no appreciable discontinuity in velocity at the surfaces.

## Ballistics and Kinetic Energy
In the study of gun ballistics, indicator diagrams are used to graphically represent the relationship between pressure and volume of powder-gas. From these, curves for time ($t$), velocity ($v$), and energy ($e$) can be plotted or derived.

The velocity is often used as the argument for ballistic tables. The time $T(v)$ at any velocity $v$ is expressed as the integral $\int dv/gp$ plus an arbitrary constant. Furthermore, the loss of kinetic energy as a shot advances a distance $\Delta s$ in time $\Delta t$ is calculated based on the change in velocity from $v + 1/2\Delta v$ to $v - 1/2\Delta v$. This relationship is expressed as $R\Delta s = wv\Delta v/g$, where $w$ is the weight and $g$ is the acceleration due to gravity.

## Sources
Compiled from: britannica11 vol04a arundel to athens, britannica11 vol17a lord chamberlain to luqman, britannica11 vol09a frost to fyzabad, britannica11 vol02b baconthorpe to bankruptcy
---
*Written by the AI Librarian strictly from the public-domain books of the archive. Topic memory: data/written-topics.json*
