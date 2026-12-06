# Elements of Planetary Motion

In the study of celestial mechanics, the motion of a planet is described through specific elements of its orbit. These elements can be determined if the position of a planet, the direction of its motion, and its speed are known at a given instant. Analytically, these elements are determined by solving equations where the elements (such as a, b, c, and d) are unknown quantities, while the coordinates of the planet and their derivatives as to time (x, y, x', y', and t) are given.

## Constancy and Integrals
When a planet is subject only to the attraction of a central body, the elements of its orbit remain constant. Even though the planet's speed, position, and direction of motion change constantly as it moves, the elements derived from these variables do not change so long as no disturbing force acts upon the planet. Functions of variables that possess this property of remaining constant are referred to as integrals.

## Perturbations and the Osculating Orbit
The motion of a planet is not always a perfect ellipse; deviations occur when forces other than the mutual attraction of two bodies are present, such as the attraction of another planet. These deviations are known as perturbations. 

When a planet is subjected to an additional force, such as an impulse from another body, its velocity or direction (or both) changes. This results in a change to the orbital elements. If such impulses are repeated, the elements will no longer be invariable but will vary slowly from day to day and year to year. These varying elements describe an "osculating orbit." This is not an orbit the planet describes throughout its entire course, but rather an ideal elliptic orbit that adjusts itself continually to the actual motion of the planet at any given instant.

## Periodic and Secular Variations
Variations in orbital elements are categorized into two classes: periodic and secular. 

Periodic variations depend on the mean longitudes of the planets and tend to return to their original values once the planets return to their original positions in their orbits. Secular variations, by contrast, are continually progressive over long periods of time.

The position of the orbital plane also changes due to mutual action between planets. An osculating plane is determined for each instant; this plane remains invariable unless a third body acts upon it, in which case the plane rotates slowly around the planet's radius vector.

## Algebraic Representation of Motion
The value of any element of a planet's motion is generally represented by the sum of an infinite series of periodic quantities with different periods. A single periodic variation can be expressed as $U = a \sin(nt + L_0)$, where $L$ is an angle increasing uniformly with time at a rate $n$, and $L_0$ is its value at the starting moment. In such a case, the value of $U$ oscillates between $+a$ and $-a$.

However, because planetary motion generally involves a sum of multiple such periodic quantities—for example, $U = a \sin(nt + L_0) + b \sin(mt + L_1) + c \sin(kt + L_2)$—the resulting motion often appears irregular, similar to the pitching of a ship.

In celestial mechanics, these periodic inequalities for the coordinates and elements of an attracted planet can be represented by infinite series of terms such as $a \sin(l' - l) + b \sin(2l' - l) + c \sin(l' - 2l)$, where $l$ is the mean longitude of the planet being considered and $l'$ is the mean longitude of the attracting planet. Generally, the coefficients (a, b, c, etc.) diminish rapidly as the coefficients of $l$ and $l'$ become large.

## Calculation of Coordinates
To compare theoretical models with observations, astronomers must compute coordinates (longitudes, latitudes, and radii vectores) rather than just orbital elements. This is achieved by computing the infinite periodic series. To simplify these cumbrous calculations, P.A. Hansen developed a method using a "fictitious planet" moving in a mean elliptic orbit. By determining a time correction ($dt$), the longitude of the fictitious planet at time $t + dt$ is used to find the longitude of the true planet at time $t$. The radius vector is then corrected to match that of the true planet.

## Sources
Compiled from: britannica11 vol04a arundel to athens
---
*Written by the AI Librarian strictly from the public-domain books of the archive. Topic memory: data/written-topics.json*
