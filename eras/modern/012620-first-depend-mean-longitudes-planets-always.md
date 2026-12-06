# Planetary Longitudes and Orbital Perturbations

In celestial mechanics, the determination of a planet's position involves analyzing variables that affect its orbit. While basic models may assume planets move in a single plane, they actually move in slightly different planes. Because of their mutual action, the position of each planet's orbital plane changes continually. This is analyzed using the method of variation of elements, where an "osculating plane" is determined for each instant. This plane remains invariable unless a third body acts upon it, in which case the plane rotates slowly around the planet's radius vector, which serves as the instantaneous axis of rotation.

## Secular and Periodic Variations

When variations of orbital elements are expressed in terms of time, they are categorized into two classes: secular and periodic. 

Periodic variations depend on the mean longitudes of the planets. These variations always tend to return to their original values once the planets return to their original positions within their orbits. In contrast, secular variations are continually progressive over long periods of time.

Periodic inequalities of the co-ordinates and elements of an attracted planet can be represented by an infinite series of terms. If $l$ is the mean longitude of the planet being considered and $l'$ is the mean longitude of the attracting planet, these inequalities are expressed as sums or differences of multiples of these mean longitudes (for example, $a \sin(l' - l) + b \sin(2l' - l) + c \sin(l' - 2l)$). While the coefficients of $l$ and $l'$ can be any integral values, the coefficients $a, b, c$, etc., generally diminish rapidly as the integral values become large.

## The Great Inequality of Jupiter and Saturn

A notable example of periodic inequalities is the "great inequality" between Jupiter and Saturn. Jupiter has an orbital period of nearly twelve years, while Saturn's is slightly less than thirty years, creating a ratio of nearly 2 to 5. Consequently, their mean longitudes move in a reversed proportion: Jupiter's annual motion is nearly 30 degrees, and Saturn's is slightly more than 12 degrees.

When these planets are in conjunction, the next conjunction occurs at an angle of nearly 240 degrees from the first. After three such conjunctions, the planets return to near their original positions, with Jupiter having completed five revolutions and Saturn two. This interaction results in an oscillation of the mean longitude; for half of a period lasting slightly more than 883 years, one planet's motion is constantly accelerated while the other is retarded, with the effects reversing for the second half of the period.

## Computational Methods and Ephemerides

To compare theoretical results with observations, astronomers must compute co-ordinates. While rigorous methods exist, they are often cumbrous. P.A. Hansen developed a modification using a "mean elliptic orbit" and a fictitious planet moving according to the law of elliptic motion. By determining a correction ($dt$) applied to the actual time ($t$), the longitude of the fictitious planet at $t + dt$ provides the longitude of the true planet at time $t$. Hansen also provided a method to correct the radius vector to match that of the true planet.

The co-ordinates of a planet—including longitude, latitude, and radii vectores—are expressed as the sum of an infinite periodic series. These are computed using tables to construct ephemerides, which show the exact daily positions of planets in the sky. Historically, the reliability of such data varied; for instance, before the 1626 publication of Kepler's *Rudolphine Table*, astronomical ephemerides were not always trustworthy, sometimes leading to longitude errors of 30 degrees in maritime navigation. In Persia, annual almanacs called *Tacuim* served as ephemerides containing the latitude and longitude of planets, as well as their conjunctions and oppositions.

## Synthetic Solution and Geodetic Application

The synthetic approach to solving planetary positions involves several stages:
1. Conceiving planets in invariable elliptic orbits to obtain approximate positions.
2. Expressing the mutual pull between planets based on these positions.
3. Using this pull to determine variations in the ideal elements through integration.
4. Correcting the expression of the pull by accounting for the previously determined variations of the elements.

This process of successive approximation continues until the outstanding error is smaller than that of the best observations.

In practical geodetic surveys, such as those in Russia, longitude values are often tied to a zero point, such as the Greenwich meridian. While triangulation is used in European Russia, the arid trans-Caspian deserts have prevented direct geodetic measurements in central Asia. In these regions, co-ordinate values for latitude and longitude are determined by other means, such as the telegraphic determination of the longitude of the Tashkent observatory relative to Pulkova.

## Sources

Compiled from: britannica11 vol04a arundel to athens, britannica11 vol17c map to mars, the travels of marco polo v1
---
*Written by the AI Librarian strictly from the public-domain books of the archive. Topic memory: data/written-topics.json*
