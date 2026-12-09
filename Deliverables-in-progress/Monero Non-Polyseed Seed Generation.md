# References


# The issue
With the current news from the NSA, speculation has arisen that there is a classical method to solve the ECDLP, which effectively means *elliptic curve signatures can be reversed by a powerful computer to obtain the private key which created them.*

An ECDLP solver could compute your private key for exposed Monero public keys, and use that private key to take those funds.

In the event that an ECDLP Solver is created, for certain Monero wallets it could derive your seed phrase. With others, it could not. Note that here, "private key" and "seed phrase" are not the same, which is the basis of the underlying issue.

There is some talk, currently in the monero community, of how to proceed to a post-quantum upgrade in line with the recent NSA advisory. 

If ECDSA is broken (that is, an ECDLP solver is able to compute private keys from public keys), then the rightful owners of funds will not be able to distinguish themselves from an attacker, as both the attacker and the rightful owner will have the private keys to the account.

Thus, the potential remedy for proving that you own the funds, is to prove, through some method like a zero-knowledge proof, that you also possess *the seed phrase* for those funds. This is a *proposed solution* to a future problem. The reason this works is that an ECDLP solver will not be able to compute the seed phrase, only the private key. In monero wallets using polyseed, the seed phrase is hashed to produce a private key, which then secures your funds. In other monero wallets, the seed phrase *is* the private key.

The proposed solution is thus to migrate funds from wallets where the seed phrase is the private key, to wallets using polyseed, where the private key is derived from the seed phrase. This will allow, in the future, for proving ownership of funds if it becomes easy for an attacker to compute your private key.

# The root cause

Some wallets use polyseed for deriving a private key from a seed phrase, and some do not. 

These are the wallets using polyseed
#TODO 

And these are the wallets NOT using polyseed
#TODO 

In the event that private keys are compromised, the seed phrase can be used as a backup method to prove ownership of funds.

Rumors are circulating that the cryptography which protects private keys is substantially weakened. If these rumors are true, knowledge of an account's private key will not be enough to distinguish them from an attacker and prevent theft of funds.

# Conditionals Affecting this Exploit

This exploit is dependent on multiple conditions:

- A powerful computer must be able to compute private keys from public keys
- This must be detected before funds move and the chain is frozen
- The monero community must hard fork to implement the freeze and agree that the solution to the problem is "proof of private key"

As conditionals increase, so does the possibility space of what can happen over time. Thus these conditionals are not necessarily all requirements, but give us a good picture of what is most likely given current knowledge.

# The Exploit

An attacker with a sufficiently powerful computer begins reversing the cryptography securing Monero accounts, computing account private keys given their public keys and signatures.

# The Damage

Loss of funds of entire accounts. Potentially all private keys could be compromised, though it should be noted that this sort of attack is likely limited by time and resources - meaning that private keys will be slowly computed, one after the other, rather than all computed in a single instant.
# The recommended Mitigation

Move monero funds from wallets which do not implement polyseed to new wallets which do implement polyseed

Using the same account or seed phrase in another wallet is not enough, a fresh wallet should be generated and funds moved there.

# The timeline for implementing solution

This is unknown, as the nature of an attack is also unknown. Therefore, worst case should be assumed, and funds should be secured as soon as possible in a non-polyseed wallet.

Factually, it would be irresponsible to comment, but check [[#Author Commentary]] for *opinions* on timeline

# The risks of implementing solution

The unknown unknowns
# Long term effects of not mitigating

# Severity

# Author Commentary

- This attack seems unlikely in the short term - there are bigger fish to fry
- Upgrading the protocol seems risky
- Moving funds is low risk but not zero risk

# Important Terms
- Polyseed
- Legacy Account
- ECDLP
- Seed Phrase
- Private Key