# The General Equations Expressing the Motion of a Planet

The study of planetary motion within celestial mechanics often begins by treating bodies, such as the sun and planets, as material particles. In this framework, the dimensions of the bodies are ignored, and the system is analyzed based on the fundamental hypothesis that each separate body is attracted toward all others according to the law of Newton.

## Analytical Method and Kinematics
The process of determining the motion of a planet begins by defining the position of each body as a material particle relative to a system of coordinate axes. This approach allows the conception of force to be eliminated from the problem, reducing it to one of pure kinematics. The laws of motion are then discovered by constructing and integrating differential equations that express the changes of the coordinates.

While these equations can be formed for any number of bodies, rigorous integration is only possible in special cases or to a limited extent. In actual celestial mechanics problems, three coordinates are necessary, resulting in three differential equations and six equations of solution.

## The Two-Body Problem
The general principles of planetary motion are exemplified by the case of two bodies, such as the sun and a planet. In this scenario, motion occurs in a fixed plane, which is taken as the plane of the orbit (the xy plane), reducing the necessary coordinates to two. 

Using the notation where $x$ and $y$ are the coordinates of the planet relative to the sun (the origin), $M$ and $m$ are the masses of the sun and planet respectively, and $r$ is the radius vector (defined by $r^2 = x^2 + y^2$), the differential equations determining the motion of $m$ relative to $M$ are:

$d^2x/dt^2 = -(M + m)x / r^3$
$d^2y/dt^2 = -(M + m)y / r^3$

Although the two bodies actually revolve around a common center of gravity, a slight modification of the equations allows for the analysis of the planet's relative motion around the sun.

## Determination of Orbit Elements
The orbit of a planet is completely determined if its position ($P$), velocity, and direction are known at an assigned moment. Analytically, the elements of the orbit ($a, b, c, d$) are determined by solving four equations where the coordinates ($x, y$), their derivatives as to time ($x', y'$), and time ($t$) are given quantities. This results in expressions where each element is a function of these variables.

Because the orbit remains unchanged unless a disturbing force acts upon it, the elements determined from these variables remain constant even as the planet's position and speed change. Functions of variables that possess this property of remaining constant are termed *integrals*.

## The Problem of Three Bodies
When considering the attraction of multiple planets upon one another, actual motion deviates from the elliptical paths described by Kepler's laws. This leads to the "problem of three bodies," which seeks to determine the motions of three bodies under mutual attraction with the same rigor Newton applied to two bodies.

While three bodies cannot be completely defined by the same means as two, certain integrals exist for any number of bodies. One such integral is the law of the conservation of the centre of gravity, which states that the centre of gravity of the entire system moves in a straight line with a constant velocity, expressed through three equations for the three rectangular coordinates.

In the solar system, approximations are possible due to specific conditions: the orbits are nearly circular, the planes of the orbits are only slightly inclined to each other, and the masses of the planets are small compared to the mass of the sun. These factors allow quantities to be developed in series based on the ratio of the masses and the inclinations and eccentricities of the orbits.

## Periodic Variations and Corrections
The value of any element of a planet's motion is generally represented by the sum of an infinite series of periodic quantities with different periods. These can be represented algebraically as harmonic motions. For example, an angle $L$ increasing uniformly with time is expressed as $L = nt + L_0$. A variation $U$ might be expressed as $U = a \sin(nt + L_0)$, or as a sum of several such terms (e.g., $U = a \sin(nt + L_0) + b \sin(mt + L_1) + c \sin(kt + L_2)$), which can result in seemingly irregular motion.

To compare these calculations with observations, the method conceived by P.A. Hansen is often used. Hansen employs a "fictitious planet" moving in a mean elliptic orbit. By determining a correction ($dt$) to the actual time $t$, the longitude of the fictitious planet at $t + dt$ provides the longitude of the true planet at time $t$. Hansen also provides a method to correct the radius vector to match that of the true planet.

## Kepler's Third Law
The rigorous relation for Kepler's third law, accounting for the masses of both the sun ($M$) and the planet ($m$), the semi-major axis ($a$), and the mean angular motion ($n$), is expressed as:
$a^3n^2 = M + m$

This demonstrates that the relation depends only on the sum of the masses.

## Sources
Compiled from: britannica11 vol04a arundel to athens
---
*Written by the AI Librarian strictly from the public-domain books of the archive. Topic memory: data/written-topics.json*
