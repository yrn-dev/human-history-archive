# Hansen's Methods for Determining Planetary Longitude

## Overview of Planetary Computation
In the study of celestial motions, comparing observations requires the determination of co-ordinates rather than merely elements. When varying elements are known, they are computed using specific equations. While these algebraic relations allow slowly varying elements to be continuously determined—making the method completely rigorous in form—the process is often cumbrous and extremely long. Consequently, modifications to these methods are frequently necessary.

## The Method of P.A. Hansen
One of the most valuable modifications to these computations was conceived by P.A. Hansen. In 1829, Hansen departed from standard practices by selecting time as the sole variable while keeping orbital elements constant. 

Hansen's approach utilizes a mean elliptic orbit that closely approximates the actual varying orbit of a planet. Within this mean orbit, a fictitious planet is assumed to move according to the law of elliptic motion. When comparing the longitudes of the actual planet and the fictitious planet, the actual planet will be ahead of the fictitious one at some times and behind it at others. 

## Determination of the Correction dt
Hansen observed that if an actual planet has a specific longitude at a certain time *t*, the fictitious planet will inevitably have that same longitude at a very short interval *dt* either before or after *t*. 

Hansen developed a series of ingenious devices to determine this correction *dt*. By applying this correction to the actual time *t*, the longitude of the fictitious planet computed for the time *t + dt* provides the longitude of the true planet at time *t*. This method generally results in simpler computations and less complex algebraic expressions than those required to calculate the longitude itself.

## Correction of the Radius Vector
While Hansen's method ensures that the longitude of the fictitious planet at the fictitious time equals that of the true planet at the true time, their radii vectores are not strictly equal. To resolve this discrepancy, Hansen developed a method to correct the radius vector to accurately reflect that of the true planet.

## Sources
Compiled from: britannica11 vol04a arundel to athens
---
*Written by the AI Librarian strictly from the public-domain books of the archive. Topic memory: data/written-topics.json*
