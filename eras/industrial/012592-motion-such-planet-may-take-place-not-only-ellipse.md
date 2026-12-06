# Planetary Motion and Celestial Mechanics

The determination of orbits is a primary problem in theoretical astronomy, serving as a necessary step for predicting the apparent motions of stars, satellites, and planets. While the orbit of a comet or a newly discovered planet can be computed from three complete observations in a single day, obtaining definitive results requires the calculation of perturbations caused by major planets.

## Types of Orbital Curves
The motion of a planet may occur in any curve of the second order. These include the ellipse, the hyperbola, and the parabola, with the parabola serving as the bounding curve between the other two. The ellipse is the only closed orbit; bodies moving in a parabola or hyperbola will recede indefinitely from their center of motion and will never return.

The motion of these bodies follows Kepler's laws. However, Kepler's laws alone cannot determine actual motion. To do so, specific facts are required for each planet: the position of the plane in which the orbit lies, the eccentricity and axes of the ellipse, and the planet's position in the orbit at a specified moment. Using these data, the position of a planet at any other time can be geometrically constructed. Specifically, the third law allows for the computation of the time of revolution, which is the time taken by the radius vector to sweep over the entire area of the orbit.

## Theorems of Motion and Velocity
Whewell's theorem states that if a point R is placed at a distance from the sun equal to the major axis of a planet's orbit (double the mean distance), the speed of the planet at any point equals the speed a body would acquire falling from point R to the planet's actual position. Consequently, speed can be expressed as a function of the major axis of the orbit and the radius vector at that moment. In parabolic orbits, the velocity at any moment is that which would be acquired by a body falling from an infinite distance.

Additionally, if multiple bodies are projected from a single point in space with the same velocity but in different directions, and are subjected only to the sun's attraction, they will all return to the point of projection at the same moment, regardless of their different orbits.

Regarding circular orbits, there is a specific velocity for every distance from the sun. If a body is projected with this velocity in any direction, the point of projection will be at the end of the minor axis of the orbit. This is because the distance from the focus is equal to the semi-major axis only at this point, making it the only point where the distance from the sun equals the mean distance.

## The Problem of Three Bodies
While the problem of two bodies was solved by Newton, the "problem of three bodies" arises from the fact that planets attract one another, causing actual motion to deviate from the elliptical paths described by Kepler. Newton's geometrical methods provided only rude approximations for these effects.

Analytical methods have since shown that relations between the motions of any number of bodies can be expressed by seven integrals (equations where certain functions of time and variables remain constant). No other algebraic integrals exist. For three bodies, these seven integrals are insufficient to completely define motion, requiring methods of approximation. In the solar system, such approximations are theoretically possible due to specific conditions:
1. The orbits are nearly circular and their planes are only slightly inclined to one another.
2. The masses of the planets are small compared to the mass of the sun, meaning orbits deviate only slightly from an ellipse during a single revolution.

One fundamental integral is the law of the conservation of the centre of gravity, which dictates that the centre of gravity of the entire system moves in a straight line with a constant velocity, expressed via three equations for the rectangular co-ordinates.

## Analytical Methods and Perturbations
Lagrange developed a method to determine the variations of the "osculating ellipse." This method focuses on the elements of the orbit rather than the co-ordinates and velocities of the planet because the elements vary very slowly. These variations are treated as small quantities; squares and products of these variations are neglected in a first solution but may be included in subsequent solutions.

In celestial mechanics, periodic inequalities of the co-ordinates and elements of an attracted planet can be represented by an infinite series of terms, such as $a \sin (l' - l) + b \sin (2l' - l) + c \sin (l' - 2l)$, where $l$ is the mean longitude of the planet and $l'$ is the mean longitude of the attracting planet.

A notable example of "terms of long period" is the great inequality between Jupiter and Saturn. Jupiter's period is nearly twelve years and Saturn's is slightly less than thirty, a ratio of nearly 2 to 5. Their annual motions are approximately 30 degrees and 12 degrees, respectively. Because of this proportion, after Jupiter has made five revolutions and Saturn two, they return to a position near their original conjunction.

## Mathematical Foundations
In a two-body system where motion occurs in a fixed plane (the xy plane), the motion of a planet ($m$) relative to the sun ($M$) is determined by two differential equations:
$\frac{d^2x}{dt^2} = - \frac{(M + m)x}{r^3}$ and $\frac{d^2y}{dt^2} = - \frac{(M + m)y}{r^3}$
where $r$ is the radius vector defined by $r^2 = x^2 + y^2$.

Furthermore, the relationship between a planet's mean distance ($a$) and its periodic time follows the laws of centrifugal force. Centrifugal force varies directly as the product of the distance from the centre of motion and the square of the angular velocity ($n$). For the centrifugal force to be balanced by the attraction of the central mass ($M$), the equation $an^2 = M/a^2$ must hold, which simplifies to $a^3n^2 = M$.

## Sources
Compiled from: britannica11 vol04a arundel to athens
---
*Written by the AI Librarian strictly from the public-domain books of the archive. Topic memory: data/written-topics.json*
