
# The issue

In the event that an ECDLP Solver is created, with certain monero wallets it could derive your seed phrase. With others, it could not. With the current news from the NSA, speculation has arisen that there is a classical method to solve the ECDLP, which effectively means *elliptic curve signatures can be reversed by a powerful computer to obtain the private key which created them.*

An ECDLP solver could compute your private key for exposed monero public keys, and use that private key to take those funds.

A method to avoid this may be to implement a turnstile, whereby funds secured by Elliptic curves are destroyed and transformed into funds secured by post-quantum crytography. If a sufficiently fast ECDLP solver is created, it could compute private keys and be indistinguishable from a legitimate owner who also possesses the private key.

By hashing the seed to obtain the private key, the legitimate owner has a bypass to beat the ECDLP solver. 

The legitimate owner can prove knowledge of the seed phrase and prove that it hashes to the private key. The ECDLP solver will not have the seed phrase, only the private key, and cannot easily reverse the hash *under our assumptions here*\*. Thus, the legitimate owner can prove ownership by revealing proof-of-knowledge of their own private key and prevent funds from being stolen via an ECDLP solver.

Some monero wallets create private keys by simply encoding seed phrases as numbers.

\**In reality, a sufficiently powerful quantum computer may be able to both reverse elliptic curve signatures AND hashes.*

# The root cause

# The (potential) exploit

# The (potential) damage

# The recommended Mitigation

# The timeline for implementing solution

# The risks of implementing solution

The unknown unknowns
# Long term effects of not mitigating
