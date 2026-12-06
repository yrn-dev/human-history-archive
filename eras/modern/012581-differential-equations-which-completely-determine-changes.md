# Differential Equations in Physical and Mathematical Systems

In the study of kinematics and mechanics, differential equations are used to express the changes of coordinates for bodies in motion. By defining the position of each body as a material particle relative to a system of coordinate axes, the process of discovering the laws of motion is reduced to the integration of these equations. While such equations can be formed for any number of bodies, rigorous integration is generally possible only in special cases or to a limited extent.

## Celestial Mechanics
In actual problems of celestial mechanics, three coordinates are necessarily involved, which leads to six equations of solution and three differential equations. However, the general principles are exemplified by a system of two bodies where motion occurs in a fixed plane. By using the orbit in which a planet revolves as the xy plane, only two coordinates are required: $x$ and $y$, representing the coordinates of the planet relative to the sun (the origin).

In this system, $M$ and $m$ represent the masses of the sun and planet, respectively, and $r$ represents the radius vector of $m$ relative to $M$ (the distance apart), defined analytically as $r^2 = x^2 + y^2$. The differential equations that completely determine the changes in the coordinates $x$ and $y$, or the motion of $m$ relative to $M$, are:

$\frac{d^2x}{dt^2} = -\frac{(M + m)x}{r^3}$
$\frac{d^2y}{dt^2} = -\frac{(M + m)y}{r^3}$

## Lubrication and Fluid Equilibrium
Differential equations are also employed to determine the equilibrium of lubricants. These are derived from the differential equations of a viscous fluid in steady motion, provided three conditions are met: the velocity is below the critical value; the fluid velocity at the surfaces matches that of the solid; and the film thickness is small compared to the radii of curvature of the surfaces and the lateral dimensions of the surfaces.

Under these conditions, terms containing $\rho$ (density) are neglected, making the equations applicable to elastic or incompressible fluids regardless of how pressure affects viscosity. For a lubricant where $\mu$ (viscosity) is constant and compressibility terms are omitted, the differential equations for equilibrium are:

$0 = -\frac{dp}{dx} - \mu \frac{du}{dx} + \frac{du}{dy} + \frac{du}{dz}$ (and similar equations for $v$ and $w$)
$0 = \frac{dp}{dy} - \mu (\frac{du}{dy} + \frac{dv}{dx})$ (and similar equations)

Furthermore, the differential equation for normal pressure at any point $x, z$ between boundaries, where $h$ is a continuous function of $x$ and $z$, is expressed as:
$\frac{d}{dx} \left( h^3 \frac{d}{dx} \frac{dp}{dx} \right) + \frac{d}{dz} \left( h^3 \frac{d}{dz} \frac{dp}{dz} \right) = 6[\mu] \left( \frac{U_0 + U_1}{dx} + \frac{2V_1}{dz} \right)$

## Mathematical Applications and Theory
In higher mathematics, differential equations appear in various forms, such as the third-order differential equation where the independent variable $x$ is the modular function $J(\tau)$. This equation is satisfied by the quotient of two independent integrals of a second-order linear differential equation satisfied by hypergeometric functions.

Historically, the study of these equations was advanced by Boole, who published a *Treatise on Differential Equations* in 1859. Boole's work emphasized the separation of symbols of operation from symbols of quantity, treating them as distinct objects of calculation. He attempted a more complete second edition of his treatise, but it remained unfinished at his death; his incomplete manuscripts were eventually printed in a supplementary volume in 1865 by Todhunter.

## Methods of Solution
Ordinary differential equations, particularly linear ones, can be solved using instruments called integraphs, a concept first suggested by Lord Kelvin. These instruments provide the solution as a curve. In cases where variables are separated—such as the equation $Xdx + Ydy = 0$ where $X = p(x)$ and $Y = \phi(y)$—graphical work combined with an integraph can be used. By finding $u$ as a function of $x$ and $v$ as a function of $y$ via the integraph, the general solution is determined as $u + v = c$.

## Sources
Compiled from: britannica11 vol03b bohemia to borgia, britannica11 vol04a arundel to athens, britannica11 vol05a bulgaria to calgary, britannica11 vol09a frost to fyzabad, britannica11 vol17a lord chamberlain to luqman
---
*Written by the AI Librarian strictly from the public-domain books of the archive. Topic memory: data/written-topics.json*
