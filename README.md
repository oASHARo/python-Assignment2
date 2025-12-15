======================================================================
PROJECT: PYTHON FUNDAMENTALS: MATHEMATICAL FORMULA IMPLEMENTATIONS
======================================================================

DESCRIPTION:
This repository contains a collection of 20 fundamental Python scripts designed to accurately implement various mathematical, scientific, and financial formulas.
All solutions are structured as simple Input-Process-Output (IPO) programs, utilizing the float() type for robust numerical inputs and f-string formatting for clear output.

This assignment demonstrates the ability to translate complex mathematical logic into functional Python code while utilizing the 'math' library and basic control flow.

----------------------------------------------------------------------
FORMULAS IMPLEMENTED (Input-Process-Output Programs)
----------------------------------------------------------------------

A. MATHEMATICAL AND GEOMETRIC CALCULATIONS
---
1.  AREA OF A RECTANGLE: A = length * width
2.  PERIMETER OF A TRIANGLE: P = a + b + c
3.  VOLUME OF A SPHERE: V = (4/3) * pi * r^3
    (Uses: math.pi, Exponentiation)
4.  VOLUME OF A CYLINDER: V = pi * r^2 * h
    (Uses: math.pi, Exponentiation)
5.  CIRCUMFERENCE OF A CIRCLE: C = 2 * pi * r
    (Uses: math.pi)

B. FINANCIAL CALCULATIONS
---
6.  SIMPLE INTEREST: SI = P * R * T
7.  COMPOUND INTEREST: A = P(1 + r/n)^(n*t), CI = A - P
    (Uses: Exponentiation, int() for compounding frequency n)
8.  FUTURE VALUE (SAVINGS): FV = PV * (1 + r)^t
    (Uses: Exponentiation)

C. PHYSICS AND ENGINEERING FORMULAS
---
9.  SPEED OF AN OBJECT: Speed = distance / time
10. FORCE (Newton's 2nd Law): F = m * a
11. KINETIC ENERGY: KE = 0.5 * m * v^2
    (Uses: Exponentiation)
12. PRESSURE: P = F / A
13. ELECTRIC POWER: P = V * I
14. WORK DONE BY A FORCE: W = F * d * cos(theta)
    (Uses: math.cos, math.radians)
15. HEAT TRANSFER: Q = m * c * dT
16. GRAVITATIONAL FORCE: F = G * m1 * m2 / (r^2)

D. HEALTH AND CONVERSION
---
17. BMI CALCULATOR: BMI = weight / (height^2)
    (Uses: Exponentiation)
18. CELSIUS TO FAHRENHEIT: F = (C * 9/5) + 32

E. QUADRATIC EQUATION SOLVER
---
19. QUADRATIC ROOTS: Solves for real roots using the Quadratic Formula.
    (Key Feature: Includes logic to check the discriminant (b^2 - 4ac)
    and reports when the roots are complex, avoiding a Python ValueError.)

----------------------------------------------------------------------
TECHNOLOGIES AND SKILLS
----------------------------------------------------------------------
* LANGUAGE: Python 3
* LIBRARIES: math
* SKILLS DEMONSTRATED: Input Handling (float/int), Formula Translation,
    F-string Formatting, Control Flow (if/else for complex roots).
======================================================================
