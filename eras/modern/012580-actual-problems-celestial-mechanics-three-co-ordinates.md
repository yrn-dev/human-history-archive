# Celestial Mechanics and the Use of Co-ordinates

Celestial mechanics is a science that began with Newton's *Principia* and was further developed by successors such as Lagrange and Laplace. It is closely linked to theoretical astronomy, a branch of science that investigates the motions of heavenly bodies using results provided by practical astronomers. While celestial mechanics is concerned with general theories, theoretical astronomy applies and modifies these theories to solve specific astronomical problems.

## Fundamental Principles and Kinematics
The science is based on the hypothesis of a system of bodies in motion—such as the sun and planets—where every separate body is attracted toward all others according to Newton's law of gravitation. The motion of these bodies is initially expressed through Newton's three laws of motion. 

In the analytic method, the conception of force is eliminated to reduce the problem to one of pure kinematics. The position of each body, treated as a material particle, is defined by a system of co-ordinate axes rather than verbal descriptions. The laws of motion are then discovered by constructing and integrating differential equations that express the changes in these co-ordinates. While such equations can be formed for any number of bodies, rigorous integration is only possible in special cases or to a limited extent.

## Co-ordinates in Two-Body and Three-Body Problems
In actual problems of celestial mechanics, three co-ordinates are necessarily required, which leads to six equations of solution and three differential equations. However, the general principles are exemplified by the two-body problem, where motion occurs in a fixed plane. By using the orbital plane of a planet's revolution as the plane of xy, only two co-ordinates are needed:
*   **x, y**: The co-ordinates of the planet relative to the sun (the origin).
*   **M, m**: The masses of the sun and planet.
*   **r**: The radius vector of the planet relative to the sun, defined by $r^2 = x^2 + y^2$.
*   **t**: Time, reckoned from a chosen epoch.

The motion of the planet relative to the sun is determined by the following differential equations:
$d^2x/dt^2 = -(M + m)x / r^3$
$d^2y/dt^2 = -(M + m)y / r^3$

When considering the "problem of three bodies," it becomes evident that the mutual attraction of planets causes their actual motion to deviate from the elliptical paths described by Kepler's laws. While Newton used geometrical methods for approximations, continental mathematicians used analytical methods to seek more rigorous determinations. One discovered integral is the law of the conservation of the centre of gravity, which states that the centre of gravity of any number of interacting bodies moves in a straight line with constant velocity; this is expressed via three equations, one for each of the three rectangular co-ordinates.

## Periodic Inequalities and Orbital Perturbations
The co-ordinates of an attracted planet may exhibit periodic inequalities. These are represented by an infinite series of terms, such as $a \sin(l' - l) + b \sin(2l' - l) + c \sin(l' - 2l)$, where $l$ is the mean longitude of the planet being considered and $l'$ is the mean longitude of the attracting planet. The coefficients of $l$ and $l'$ can be any integral values, though the coefficients $a, b, c$, etc., generally diminish rapidly as the integral values become large.

In theoretical astronomy, determining orbits is a primary task. While a new comet or planet's orbit can be computed from three observations in a single day, definitive results require computing perturbations caused by major planets.

## Systems of Co-ordinates and Observation
Practical astronomy focuses on measuring the co-ordinates of heavenly bodies based on the law that light moves in a right line in the voids of space. Of the three co-ordinates, the radius vector cannot be measured directly and must be inferred through physical theories and indirect measurements. The other two co-ordinates, which define direction, are measured directly.

Depending on the system used, the co-ordinates are defined as follows:
*   **Apparent System**: Altitude or Zenith Distance (Latitudinal) and Azimuth (Longitudinal).
*   **Equatorial System**: Declination or Polar Distance (Latitudinal) and Right Ascension (Longitudinal).
*   **Ecliptic System**: Latitude or Ecliptic Polar Distance (Latitudinal) and Longitude (Longitudinal).

The vernal equinox serves as the initial point for measurements in the equatorial and ecliptic systems. The ecliptic—the great circle the sun appears to describe annually around the celestial sphere—intersects the celestial equator at the equinoxes at an angle of 23 deg. 27'.

## Sources
Compiled from: britannica11 vol04a arundel to athens
---
*Written by the AI Librarian strictly from the public-domain books of the archive. Topic memory: data/written-topics.json*
