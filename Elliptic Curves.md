# Definition of a Curve
From Claude:
> The standard (short Weierstrass) form is **y² = x³ + ax + b**, where 4a³ + 27b² ≠ 0 so the curve has no cusps or self-intersections

Note that generally curves have some field defined such that every `x` is actually a `mod P`
# Invalid points and twists
It's possible to have an `x` without a `y`, because computers do math on integers. Trying to pass through an `(x,y)` pair may be invalid if it doesn't satisfy the curve equation. This is an invalid curve attack.

Sometimes a pair is invalid on the main curve, but valid on a "twisted" curve, where a twist is just multiplying the `y^2` term by a constant `d`

### Twist example

Imagine a curve on field F5 - where all numbers x and y must be integers less than 5. This actually means that all inputs are mod-5.

`y² = x³ + x + 1`

For x = 1 (where x could be 1, 6, 11, etc)... `y^2 = 1 + 1 + 1 = 3`
This gives `y = sqrt(3)`, which is not an integer

The twisted curve gives us a valid point

`2*y² = x³ + x + 1` (here, `d = 2`)

Plugging in `x=1`...
`2*y^2 = 1 + 1 + 1 = 3` ----> solution at `y=2` because `2*y^2 = 8`, and `8 mod(5) = 3`
Also note that there's a solution at `y=3`, because `2*3*3 = 18` and `18 mod(5) = 3`.
# Curve Cycles

Curve cycles are sets of elliptic curves where each curve's **group order** equals the size of the next curve's **base field**. This causes the last curve to loop back to the first

# Math operations
## Addition

When you add two points together, the sum is wherever a line drawn between both points intersects the curve for a third time, reflected across the x axis.

For the SAME Point added to itself (point doubling) the tangent line of the curve at that point is used, and the next curve intersection, reflected across the x axis, is the sum.



## Division

#TODO explain this and the others as well


# FCMP
*See [[FCMP]]*

FCMP is built on **Curve Trees** which means they require a curve cycle. 

Current design (December 2026) relies on the Helios and Selene curves 

# Terms
- **Base Field**: the set of numbers that point coordinates can come from in an elliptic curve. For example, all integers, mod some prime `p`, is the Base Field (this is typically true for real-world ECDSA).
- **Group order**: How many points are in the group formed on the curve. The number of valid points for a given curve 
- **Hasse's Theorem:** says that group order is within `2*sqrt(p)` of `p+1`.
- **Prime Field:** A set composed of only the integers 0 to `p-1` where p is some prime. These are the base fields for the ECDSA algorithms in crpyto, generally
- **Prime Curve:** A curve where the base field is a ***prime field***.
- **Twist:** A curve defined by multiplying the `y^2` parameter of some curve by a constant, `d`, where `d` is not a square mod P ( #TODO check this definition). We can call this curve a "twisted curve of" the original curve
- **Torsion:** A point `T` has torsion if `nT = O`, where `n` is small ( #TODO how is small defined?) and `O` is the identity
- **Identity point:** Used a lot in operations within curves. The identity point in Weierstrass curves is a specially defined point "at infinity", while edwards curves have an identity at (0,1).
- **Birationality:** curves are birational if their inputs can be mapped between each other #TODO better definition

# Open Questions
- [x] What is group order and what is base field? Whats the difference
	- [x] Is the size of the base field always `p`, or is it all integers?
- [ ] Does Hasse's theorem allow for group order to be greater than base field?
- [ ] what does "looping back" mean
- [ ] What is a "curve tree"
- [ ] What are the Helios and Selene Curves?
	- [ ] Why did monero developers initially select those curves?
	- [ ] How can they prove these curves are cyclical?
- [ ] What makes a curve "elliptic" anyhow?
- [ ] What does a "field's characteristic" mean? In the context of defining an elliptic curve, the field's characteristic is listed as having to be either 2 or 3... for some reason