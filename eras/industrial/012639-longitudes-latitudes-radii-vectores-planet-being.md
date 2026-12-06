# The Longitudes, Latitudes and Radii Vectores of a Planet

In the study of celestial mechanics, the position of a heavenly body is completely defined by three specific co-ordinates: the radius vector, the longitude, and the latitude. These quantities allow for the precise location of a planet in space relative to a fixed origin and fundamental plane.

## Definition of Co-ordinates
The position of a point in space, such as the center of a heavenly body (P), is determined relative to an origin (O) and a fundamental axis (OZ) passing through that origin. A fundamental plane is established at the origin, with a fixed initial line (OX) used to define directions.

The three co-ordinates are defined as follows:
*   **Radius Vector:** The length of the line OP, representing the distance of the body from the origin.
*   **Longitude:** The angle XOQ, formed by the initial line OX and the projection of the radius vector upon the fundamental plane. This longitudinal co-ordinate is also referred to as Azimuth or Right Ascension depending on the system used.
*   **Latitude:** The angle QOP, which the radius vector makes with the fundamental plane. This is known as the latitudinal co-ordinate. In some instances, the complementary angle ZOP, called the polar distance, is used instead. Because the angle ZOQ is a right angle, the sum of the polar distance and the latitudinal co-ordinate is always 90 degrees.

## Determination of Planetary Motion
While Kepler's laws provide a foundation, they do not independently enable the determination of actual planetary motion. To find the position of a planet at any given time, specific data is required: the eccentricity and axes of the ellipse, the position of the plane in which the ellipse lies, and the position of the planet in the orbit at a specified moment. 

The third law of Kepler allows for the computation of the time of revolution, which is the time taken by the radius vector to sweep over the entire area of the orbit. The process of constructing successive radii vectores from an original position is referred to as Kepler's problem.

## Perturbations and Variations
Planets do not move in a single shared plane; rather, they move in slightly different planes. Because of their mutual action, the position of each planet's orbital plane changes continually. This is managed through the "variation of elements," where an osculating plane is determined for each instant. This plane rotates slowly around the radius vector of the planet, acting as an instantaneous axis of rotation, whenever a third body acts upon it.

Variations of elements are categorized into two classes:
1.  **Periodic Variations:** These depend on the mean longitudes of the planets and return to their original values once the planets return to their original orbital positions.
2.  **Secular Variations:** These are continually progressive over long periods of time.

The interaction between two planets can result in an oscillation of the mean longitude. For example, if the angle of annual motion is $5n' - 2n$, a full cycle of 360 degrees takes slightly more than 883 years. During half of this period, one planet's motion is constantly accelerated while the other is retarded; in the second half, these effects are reversed.

## Computational Methods
The longitudes, latitudes, and radii vectores of a planet can be algebraically expressed as the sum of an infinite periodic series. Periodic inequalities of the co-ordinates may be represented by terms such as $a \sin (l' - l) + b \sin (2l' - l) + c \sin (l' - 2l)$, where $l$ is the mean longitude of the planet and $l'$ is that of the attracting planet.

To facilitate the finding of co-ordinates at any moment, tables are constructed. These are used by national Ephemerides to create daily records of the exact positions of planets in the sky.

One significant modification to these computations was conceived by P.A. Hansen. Hansen's method utilizes a fictitious planet moving in a mean elliptic orbit that closely approximates the actual varying orbit. By determining a correction ($dt$) to the actual time ($t$), the longitude of the fictitious planet at time $t + dt$ is made equal to the longitude of the true planet at time $t$. Because the radii vectores of the fictitious and true planets are not strictly equal, Hansen developed a method to correct the radius vector to match that of the true planet.

## Historical Application
Historically, the inability to accurately determine longitude was a significant challenge for mariners. While the cross-staff, astrolabe quadrant, or quadrant allowed for the determination of latitude, longitude often relied on dead reckoning. Early astronomical ephemerides were frequently untrustworthy, leading to errors in longitude as large as 30 degrees. More exact results became available following the 1626 publication of Kepler's *Rudolphine Table*.

In other cultures, such as in Persia, annual almanacs known as *Tacuim* (or *Taḳwím*) served as ephemerides. These texts contained the latitude and longitude of planets, as well as their oppositions and conjunctions, and were used to guide daily life and predictions.

## Sources
Compiled from: britannica11 vol04a arundel to athens, britannica11 vol17c map to mars, the travels of marco polo v1
---
*Written by the AI Librarian strictly from the public-domain books of the archive. Topic memory: data/written-topics.json*
