# The Relation Between the Periodic Time of a Planet and its Mean Distance

The relationship between the periodic time of a planet and its mean distance from the sun is a fundamental principle of celestial mechanics, approximately expressed by Kepler's third law. This relation can be derived from the laws of centrifugal force and refined through the consideration of planetary masses.

## Mechanical Basis and Kepler's Third Law
The relation between a planet's periodic time and its mean distance follows from the principle that centrifugal force varies directly as the product of the distance of the moving body from the center of motion and the square of its angular velocity. For bodies revolving around a central mass, their velocities must ensure that the centrifugal force of each is balanced by the attraction of the central mass. Consequently, this force varies inversely as the square of the distance.

If $M$ represents the central mass, $n$ the angular velocity, and $a$ the distance, the balance of these two forces is expressed by the equation $an^2 = M/a^2$, which simplifies to $a^3n^2 = M$, where $M$ is a constant. Because the periodic time varies inversely as $n$, this equation expresses Kepler's third law. This reasoning assumes the orbit is a circle of radius $a$ and that the mass of the planet is negligible.

## Rigorous Relation and Planetary Mass
A more rigorous expression of this relation accounts for the masses of both the sun and the planet. By using $M$ and $m$ for the respective masses of the sun and planet, $a$ for the semi-major axis of the orbit, and $n$ for the mean angular motion in a unit of time, the relation is expressed as $a^3n^2 = M + m$.

A noteworthy aspect of this theorem is that the relation depends solely on the sum of the masses. Therefore, if any portion of the sun's mass were transferred to the planet, the relation would remain unchanged. Kepler's third law reflects the fact that the mass of the sun is the same for all planets; it only deviates from absolute truth to the extent that the masses of the planets differ from one another by quantities that are a small fraction of the sun's mass.

## Application in Determining Motion
While Kepler's laws provide the general relation, they do not independently determine the actual motion of planets. To find the position of a planet at any given time, specific data are required: the eccentricity and axes of the ellipse, the position of the orbital plane, and the planet's position in the orbit at a specified moment. 

The third law specifically allows for the computation of the time of revolution, which is the time taken by the radius vector to sweep over the entire area of the orbit. The subsequent process of constructing successive radii vectores is known as Kepler's problem.

## Periodic Inequalities and Planetary Interaction
The mean motion of planets is subject to periodic inequalities. These are often represented by infinite series of terms involving the sums or differences of multiples of the mean longitudes of the planets. For example, if $l$ is the mean longitude of the planet being considered and $l'$ is that of the attracting planet, inequalities may be represented as $a \sin (l' - l) + b \sin (2l' - l) + c \sin (l' - 2l)$, and so on.

A prominent example of these "terms of long period" is the great inequality between Jupiter and Saturn. The period of Jupiter is nearly twelve years, while Saturn's is slightly less than thirty years, placing them in a ratio of nearly 2 to 5. Their mean longitudes move in the reverse proportion: Jupiter's annual motion is nearly 30 degrees, and Saturn's is slightly more than 12 degrees. 

This relationship results in a cycle where conjunctions occur at intervals. After three conjunctions, Jupiter has completed five revolutions and Saturn two, returning them to near their original positions. The continued mutual action of these planets causes an oscillation of the mean longitude; for half of a period (approximately 883 years), one planet's motion is constantly accelerated while the other is retarded, with the effects reversing for the second half of the period.

## Computational Methods
To compare theoretical results with observations, astronomers compute co-ordinates. One method involves the variation of elements, though this can be cumbrous. An alternative is Hansen's method, which utilizes a "fictitious planet" moving in a mean elliptic orbit that closely approximates the actual varying orbit. 

Hansen's method determines a correction $dt$ applied to the actual time $t$. The longitude of the fictitious planet computed for $t + dt$ provides the longitude of the true planet at time $t$. Because the radii vectores of the fictitious and true planets are not strictly equal, Hansen developed a method to correct the radius vector to match that of the true planet.

## Sources
Compiled from: britannica11 vol04a arundel to athens
---
*Written by the AI Librarian strictly from the public-domain books of the archive. Topic memory: data/written-topics.json*
