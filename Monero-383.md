
This page details the planned upgrade of monero to 383 bit curves for classical ECDLP-solver resistance. 

See the [gist by Tevador on github](https://gist.github.com/tevador/78a590c417eb40005f2264957035363a) 

# New curves

Three new curves:
- M-383: Montgomery curve defined over Fp - intended to be used for Diffie-Hellman key exchange
- Helios-383: main application later curve for spend autorization proofs, commitments and range proofs. Short weierstrass curve defined over Fp
- Selene-383: amicable curve for Helios-383, intended to be used in the curve-tree based membership proof. Short weierstrass curve

```
The three primes are:

- p=2383−187
- q=2383−1808448902127852714856929094364657048653495778980745045745
- ℓ=2380+166236275931373516105219794935542153308039234455761613271

In hexadecimal:

0x7fffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffffff45
0x7fffffffffffffffffffffffffffffffffffffffffffffffb63ee99829cad5ad95c413bf422c18410871b8078482190f
0x10000000000000000000000000000000000000000000000006c79673ac36ba6e7a32576f7b1b249e46bbc225be9071d7

The curve definitions are:

- M-383: y2=x3+Ax2+x(modp)
- Helios-383: y2=x3−3x+bp(modp)
- Selene-383: y2=x3−3x+bq(modq)

with

- A=2065150
- bp=7639288295809514097687283186162697497866061114373007597070033237731136686616989469672696985202035965371064560264587
- bq=7939598898764573883092720603167237231165909134421251333331805229347575110821546377864137543705280034751459447637776
```

# About Helios and Selene

- Helios and Selene are cyclical with each other because the number of valid points in one equals the prime modulus of the other and vice versa
	- "The number of valid points" is defined as (x,y) integer pairs that satisfy the curve equation for both curves
	- The modulus is just some prime number that the curve defines
	- The "set of valid points" also includes a "point at infinity" btw.
- Helios and Selene are "constructed" to have a specific order. This is done by choosing a `D` parameter. Doing this allows the curves to be [cyclical](Elliptic%20Curves.md#Curve%20Cycles) with each other
# Open Questions
- [ ] Tevador says that this "diff would technicall work but would take a month to run". He also claims this work is not parallelizeable because of sagemath. What does this do, and why is it importnat?
	- https://github.com/monero-project/research-lab/issues/170#issuecomment-7466808016