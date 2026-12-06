# Functions and Planetary Motion

The study of functions in mathematics and the determination of planetary positions involve the analysis of variables, limits, and the behavior of complex and real quantities.

## Functions of Real and Complex Variables
In mathematics, a function is defined as a variable number whose value depends on the values of one or more other variable numbers. The theory is divided into two primary categories: functions of real variables, which involve only real numbers, and functions of complex variables, which involve complex or imaginary numbers.

The theory of functions of a complex variable includes the study of complex numbers, conformal representation, and the proof that algebraic equations possess complex roots if they do not have real ones. Key concepts in this field include:
*   **Limiting Operations:** These define simple functions of a complex variable, such as the generalized logarithm (denoted by $\lambda(z)$) and the exponential function.
*   **Trigonometric Generalizations:** The exponential function $\exp(z)$ is used to define complex versions of sine and cosine. For example, $\cos z = 1/2[\exp(iz) + \exp(-iz)]$ and $\sin z = -1/2i[\exp(iz) - \exp(-iz)]$. These functions follow ordinary relations but their moduli are not inferior to unity; for instance, $\cos i$ is greater than unity.
*   **Complex Integration:** This involves the definition of a function of a complex variable, the establishment of a complex integral, and Cauchy's theorem. Further applications include Laurent's theorem and the expansion of functions as power series.

## Singularities and Monogenic Functions
The study of complex functions leads to the identification of singular points and the definition of monogenic functions, as proposed by Weierstrass. Singularities are categorized as follows:
*   **Poles:** A point where a function is expressible as a quotient of converging power series, where the denominator series vanishes but the numerator does not (or can be reduced to a form where it does not).
*   **Polar Points of Indetermination:** Points where both the numerator and denominator converging power series vanish. In cases where $p > 2$, these are not merely isolated points, which increases the difficulty of the theory compared to functions of one variable.
*   **Essential Singularities:** Any singularity that does not fit the descriptions of a pole or a polar point of indetermination.
*   **Points at Infinity:** Points where any one of the variables is indefinitely great.

A single valued function without essential singularities for infinite or finite values is necessarily a rational function of the variables. Functions with no singularities for finite values are called integral functions and are expressible by a power series converging for all finite values.

## Meromorphic and Periodic Functions
Meromorphic functions occur in the inversion of algebraic integrals of the first kind for $p > 1$. These functions are periodic, meaning they remain unaffected when variables are simultaneously increased by proper constants. This theory is an extension of doubly periodic functions and can be reduced to the study of a single integral function known as the Theta Function. The Theta Function is expressed as a series of positive and negative integral powers of quantities $\exp(c_1u_1), \exp(c_2u_2), \dots \exp(c_p u_p)$.

## Limits and Integration
A function has a limit at a point $a$ if, for any positive $\epsilon$, there is a corresponding $h$ such that the difference between the values of the function at any two points $x$ and $x'$ in the neighborhood of $a$ (excluding $a$) is less than $\epsilon$. In functions of several variables, the domain of the argument is represented by a plane. Limits can also exist at an infinite distance if the difference between function values remains smaller than $\epsilon$ when one or more coordinates exceed a number $N$ in absolute value.

Regarding integration, if a function $F(x)$ has an integrable differential coefficient $F'(x)$, then the integral of $F'(x)dx$ differs from the original function by a constant only. The "first theorem of the mean" states that if $\phi(x)$ is one-signed throughout an interval between $a$ and $b$, there exists a number $M$ (between the greatest and least values of $f(x)$) such that $\int_a^b M \phi(x)dx = \int_a^b f(x)\phi(x)dx$.

## Planetary Position and Orbit Elements
In astronomy, the position of a planet is determined by variables. While it is often supposed that a planet moves in a plane, they actually move in slightly different planes, causing the position of the orbital plane to change continually due to mutual action. This is analyzed using the variation of elements.

An osculating plane is determined for each instant based on position and velocity in three coordinates. This plane remains invariable unless a third body acts upon it, in which case the plane rotates slowly around the planet's radius vector. Variations of these elements are classified as:
*   **Periodic:** These depend on mean longitudes and return to original values when planets return to their original orbital positions.
*   **Secular:** These are continually progressive over long periods of time.

If the position, direction, and speed of a planet are known at a point $P$, the elements of the orbit can be determined. These elements remain constant as long as no disturbing force acts, even though the planet's position and speed change. Functions of variables that remain constant in this manner are termed integrals.

## Sources
Compiled from: britannica11 vol04a arundel to athens, britannica11 vol09a frost to fyzabad
---
*Written by the AI Librarian strictly from the public-domain books of the archive. Topic memory: data/written-topics.json*
