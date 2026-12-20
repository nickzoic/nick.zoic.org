---
title: "Even Smoother: Polynomial Trajectories on a Microcontroller"
layout: article
uses_mathjax: 3
tags:
  - robots
  - maths
date: '2026-12-18'
---

## Finding Polynomial Trajectories

This article follows on from
[Smooth Move: Taming Trajectories with Polynomials](art/smooth-move-taming-trajectories-with-polynomials/) 
in which we set up six equations and used some matrix math to find
our six polynomial coefficients:

`$ \begin{bmatrix}0 & 0 & 0 & 0 & 0 & 1 \\ t^5 & t^4 & t^3 & t^2 & t & 1 \\ 0 & 0 & 0 & 0 & 1 & 0 \\ 5 t^4 & 4 t^3 & 3 t^2 & 2 t & 1 & 0 \\ 0 & 0 & 0 & 2 & 0 & 0 \\ 20 t^3 & 12 t^2 & 6 t & 2 & 0 & 0 \end{bmatrix} \begin{bmatrix} a_5 \\ a_4 \\ a_3 \\ a_2 \\ a_1 \\ a_0 \end{bmatrix} = \begin{bmatrix} x_0 \\ x_T \\ x'_0 \\ x'_T \\ x''_0 \\ x''_T \end{bmatrix} $`

## Simplifying the problem

There's a lot of zeros and ones in that matrix though:
can we simplify the matrix and eliminate some steps?

From the 1st, 3rd and 5th matrix rows
it's easy to see that three of the coefficients come from a single input:

`$ x_0 = a_0 \quad ; \quad x'_0 = a_1 \quad ; \quad x''_0 = 2 a_2 $`

Then we can rewrite our problem as three equations to solve:

`$ \begin{align}
x_t   &= a_5 t^5    &+& a_4 t^4    &+& a_3 t^3   &+& a_2 t^2               &+& a_1 t  &+& a_0 \\
      &= a_5 t^5    &+& a_4 t^4    &+& a_3 t^3   &+& \frac{1}{2} x''_0 t^2 &+& x'_0 t &+& x_0 \\[1ex]
x'_t  &= 5 a_5 t^4  &+& 4 a_4 t^3  &+& 3 a_3 t^2 &+& 2 a_2 t               &+& a_1 \\
      &= 5 a_5 t^4  &+& 4 a_4 t^3  &+& 3 a_3 t^2 &+& x''_0 t               &+& x'_0 \\[1ex]
x''_t &= 20 a_5 t^3 &+& 12 a_4 t^2 &+& 6 a_3 t   &+& 2 a_2 \\
      &= 20 a_5 t^3 &+& 12 a_4 t^2 &+& 6 a_3 t   &+& x''_0
\end{align} $`

## Inverting 3x3 Matrices

So now we've got three equations and three unknowns left,
so we can solve for a much smaller matrix:

`$ \begin{bmatrix} t^5 & t^4 & t^3 \\ 5 t^4 & 4 t^3 & 3 t^2 \\ 20 t^3 & 12 t^2 & 6 t \end{bmatrix} \begin{bmatrix} a_5 \\ a_4 \\ a_3 \end{bmatrix} = \begin{bmatrix} x_t - x_0 - x'_0 t - \frac{1}{2} x''_0 t^2 \\ x'_t - x'_0 - x''_0 t \\ x''_t - x''_0 \end{bmatrix} $`

Which looks messy, but remember we know `$ x_0 $`, `$ x_t $`, `$ x'_0 $`,
`$ x'_t $`, `$ x''_0 $`, `$ x''_t $` and `$ t $`, so everything
on the right hand side, and the 3x3 matrix only depends on `$ t $`:

`$ M(t) = \begin{bmatrix}t^5 & t^4 & t^3 \\ 5 t^4 & 4 t^3 & 3 t^2 \\ 20 t^3 & 12 t^2 & 6 t \end{bmatrix} $`

Once we find `$ M^{-1}(t) $`, we can calculate all our coefficients `$ a_n $`
efficiently and there's our trajectory planned in just a handful of multiplications:

`$ \begin{bmatrix} a_5 \\ a_4 \\ a_3 \end{bmatrix} = M^{-1}(t) \begin{bmatrix} x_t - x_0 - x'_0 t - \frac{1}{2} x''_0 t^2 \\ x'_t - x'_0 - x''_0 t \\ x''_t - x''_0 \end{bmatrix} $`

`$ a_2 = \frac{1}{2} x''_0 \quad ; \quad a_1 = x'_0 \quad ; \quad a_0 = x_0 $`

This is handy because [inverting 3x3 matrices is easy](https://en.wikipedia.org/wiki/Methods_of_matrix_inversion#Inversion_of_3_%C3%97_3_matrices):
there's an algebraic solution, so we could just write a 
function `invert_3x3_matrix` and be done with it.

First we need to find the determinant:

`$ det(\begin{bmatrix} a & b & c \\ d & e & f \\ g & h & i \end{bmatrix}) = a(ei-fh) + b(fg-di) + c(dh-eg) $`

If the determinant is zero, it indicates that we can't invert `$ M $`.
If it isn't, we can calculate the inverse matrix `$ M^{-1} $` with
some simple algebra:

`$ \begin{bmatrix} a & b & c \\ d & e & f \\ g & h & i \end{bmatrix}^{-1} = \frac{1}{det(\Biggl[\begin{smallmatrix} a & b & c \\ d & e & f \\ g & h & i \end{smallmatrix}\Biggr])} \begin{bmatrix}
    ei - fh                 & ch - bi               & bf - ce \\
    fg - di                 & ai - cg               & cd - af \\
    dh - eg                 & bg - ah               & ae - bd
\end{bmatrix} $`

## Further!

But we can go further!  Our matrix `$ M(t) $` is all polynomial terms of `$ t $`, and
we have an algebraic expression for `$ M^{-1}(t) $` so let's expand the
expressions and collect like terms, starting with the determinant:

`$ \begin{align}det(\begin{bmatrix} t^5 & t^4 & t^3 \\ 5 t^4 & 4 t^3 & 3 t^2 \\ 20 t^3 & 12 t^2 & 6 t \end{bmatrix}) &= t^5(4t^3 6t - 3t^2 12t^2) + t^4(3t^2 20t^3 - 5t^4 6t) + t^3(5t^4 12t^2 - 4t^3 20t^3) \\ &= t^5(24t^4 - 36t^4) + t^4(60t^5 - 30t^5) + t^3(60t^6 - 80t^6) \\ &= -12 t^9 + 30t^9 - 20t^9 \\ &= -2t^9 \end{align} $`

Okay that went surprisingly well.
The only way the determinant is zero is if `$ t = 0 $`, which makes sense:
there's no trajectory which will get you to a new state in zero time,
and for any other length of time we'll be able to work out a trajectory.

Let's try the rest of the inversion:

`$ \begin{align}M^{-1}(t) &= \frac{1}{det(M)} \begin{bmatrix}
    ei - fh                 & ch - bi               & bf - ce \\
    fg - di                 & ai - cg               & cd - af \\
    dh - eg                 & bg - ah               & ae - bd
\end{bmatrix} \\ &= \frac{-1}{2t^9} \begin{bmatrix}
    4t^3 6t - 3t^2 12t^2    & t^3 12t^2 - t^4 6t    & t^4 3t^2 - t^3 4t^3 \\
    3t^2 20t^3 - 5t^4 6t    & t^5 6t - t^3 20t^3    & t^3 5t^4 - t^5 3t^2 \\
    5t^4 12t^2 - 4t^3 20t^3 & t^4 20t^3 - t^5 12t^2 & t^5 4t^3 - t^4 5t^4
\end{bmatrix} \\ &= \frac{-1}{2t^9} \begin{bmatrix}
    -12t^4                  & 6t^5                  & -t^6 \\
    30t^5                   & -14t^6                & 2t^7 \\
    -20t^6                  & 8t^7                  & -t^8
\end{bmatrix} \\ &= \begin{bmatrix}
    \frac{6}{t^5} & \frac{-3}{t^4} & \frac{1}{2t^3} \\
    \frac{-15}{t^4} & \frac{7}{t^3} & \frac{-1}{t^2} \\
    \frac{10}{t^3} & \frac{-4}{t^2} & \frac{1}{2t}
\end{bmatrix}\end{align} $`

Neat!
So now we've got an easy way to calculate all our coefficients directly:

`$ \begin{bmatrix} a_5 \\ a_4 \\ a_3 \end{bmatrix} = \begin{bmatrix}
    \frac{6}{t^5}   & \frac{-3}{t^4} & \frac{1}{2t^3} \\
    \frac{-15}{t^4} & \frac{7}{t^3}  & \frac{-1}{t^2} \\
    \frac{10}{t^3}  & \frac{-4}{t^2} & \frac{1}{2t}
\end{bmatrix} \begin{bmatrix}
    x_t - x_0 - x'_0 t - \frac{1}{2} x''_0 t^2 \\
    x'_t - x'_0 - x''_0 t \\
    x''_t - x''_0 \end{bmatrix} $`

`$ a_2 = \frac{1}{2} x''_0 \quad ; \quad a_1 = x'_0 \quad ; \quad a_0 = x_0 $`

This could then be further expanded out to get individual
equations for `$ a_n $`, but this'll do for now, it's time to go
implement this in [Tiny XYZ](https://codeberg.org/nickzoic/tiny-xyz/)!

## Further work

* Once we've got equations for each of the coefficients `$ a_n $`
    we can also work out equations for derivatives `$ a'_n $`, `$ a''_n $`
    and `$ a'''_n $` ... and since these will be
    [quartic](https://en.wikipedia.org/wiki/Quartic_equation)
    (or less) we can find the roots algebraically as well and
    therefore equations for the extrema of `$ x $`, `$ x' $`
    and `$ x'' $`, and maybe turn it all inside out to find a
    suitable `$ t $` algebraically rather than iteratively
    (although, frankly, it's pretty quick already).

* Trajectories which can't be fit into the constraints will not
    converge, and will raise an error.
    For example, a trajectory ending with
    `$ x_t=0 $` and `$ x'_t=10 $` is impossible to achieve because the trajectory
    needs some space to "run up" to speed, but `$ x $` can't be less than zero.
    However at the moment there's nothing stopping a trajectory for
    `$ x_t=0 $` and `$ x'_t=-10 $` which would run the axis right up to the
    home position at speed, leaving no room to decelerate before
    crashing the axis into the home stop.
    Every planned trajectory musy also include a plan for a stopping phase.

* My main focus here is on supporting
    [Tiny Zoo](https://codeberg.org/nickzoic/tiny-zoo/)
    but this work could also be used in 
    [GRBL](https://github.com/grbl/grbl) or 
    [Marlin](https://marlinfw.org/) to calculate better
    `G0` paths allowing for constant speed `G1`/`G2`/`G3`/`G5`
    paths.
