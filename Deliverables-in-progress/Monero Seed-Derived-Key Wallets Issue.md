# Summary

_A claim was made that "seed phrase\[s\] created with the default Monero wallet \[are not\] quantum-safe. Move your funds now." This claim comes from [issue #169 of the `monero-project/research-lab` GitHub repo](https://github.com/monero-project/research-lab/issues/169)._

_The default Monero wallet (monero-gui, monero-cli, etc) does not separate the private key and the seed phrase. The two values are equal, while other wallets hash the seed phrase to get the private key. After [recent announcements regarding weaknesses in elliptic curve cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) there's now a fear that private keys could be computed by an attacker. There is an argument that the default monero wallets are vulnerable to a hack which obtains the private key, and will not be able to recover funds by "proof of seed phrase" which the other wallets can do._

For some wallets, the private key is *derived from the seed phrase* via hashing. In the Monero default wallet this is not true; *the seed phrase is the private key*. 

It seems likely that soon, a powerful computer will be able to compute private keys from public keys. However, it seems unlikely that this computer would also be able to compute the seed phrase from a private key. 

In the case of widespread hacks, Monero *could* require users to prove ownership of their *seed phrase* instead of their private key. It is believed that a powerful computer cannot reverse the hashing that converts a seed phrase into a private key, so this would allow owners of some wallets to rescue their funds. This is possible for many wallets, however, users with the current default Monero wallet would NOT be able to do so, rendering their funds not rescuable.

Thus the issue relies on some conditions:
- A powerful computer must reverse the public key computation to obtain private keys.
- Then, this must be recognized as widespread
- The attacker must not be able to reverse the private key derivation to obtain Seed phrases. This is probable given what we know now
- The Monero chain must be frozen or rolled back to prevent fund movement and triage the attack.
- The Monero community must agree to a proof-of-seed recovery mechanism

If these conditions are met, then anyone who did not move their funds to a derived-key wallet (where the key is _derived from_ the seed) would be very sad. 

The mitigation for this attack seems simple and low-cost; move your funds to a different wallet. But it should it should be noted that this appears to be a protection against a relatively improbable sequence of events, and that moving funds "just to be safe" may incur user error leading to loss of funds. Also note that the mitigation simply makes it *possible to rescue your funds more easily* in the event you are hacked, it does not prevent hacks.

# Status of different wallets

Some wallets derive a private key from a seed phrase, and some do not. The belief is that derived-key wallets are "safer".

**These are the wallets using derived-keys** and their method of key-derivation as explained by [GitHub user `perfect-daemon` in issue #169](https://github.com/monero-project/research-lab/issues/169). Basically, these can be considered "safer" wallets. Note that more bits of protection means a wallet is safer.

| Wallet                                                                                                                 | Bits of protection | Derivation method                    |
| ---------------------------------------------------------------------------------------------------------------------- | ------------------ | ------------------------------------ |
| `ledger` with 24 words<br>                                                                                             | <=128              | PBKDF2-HMAC-SHA512 with 2048 rounds  |
| `trezor` with 24 words<br>                                                                                             | <=128              | PBKDF2-HMAC-SHA512 with 2048 rounds  |
| `trezor` with 33 words of Shamir backup<br>                                                                            | <=128              | HMAC-SHA512                          |
| `wallet2_electrum_hashed` with 25 words<br>                                                                            | <=128              | Keccak256                            |
| `cake` with 24 words<br>                                                                                               | <=128              | PBKDF2-HMAC-SHA512 with 2048 rounds  |
| `trezor` with 18 words<br>                                                                                             | <=108              | PBKDF2-HMAC-SHA512 with 2048 rounds  |
| `polyseed` with 16 words<br>Used by Feather wallet, and by monero-wallet-cli and monero-wallet-rpc **on master**\*<br> | <=89               | PBKDF2-HMAC-SHA256 with 10000 rounds |
| `trezor` with 12 words<br>                                                                                             | <=76               | PBKDF2-HMAC-SHA512 with 2048 rounds  |
| `cake` with 12 words<br>                                                                                               | <=76               | PBKDF2-HMAC-SHA512 with 2048 rounds  |
| `trezor` with 20 words of Shamir backup<br>                                                                            | <=68               | HMAC-SHA512                          |
| `mymonero` with 13 words                                                                                               | <=64               | Keccak256                            |

\**See [[#"Released" versus "master" Monero default wallets]]* 

The current released versions of the Monero default wallets are considered **UNSAFE** against this vulnerability:

- `monero-wallet-gui`
- `monero-wallet-cli`
- `monero-wallet-rpc`

Consider all releases up to and including `v0.18.5.5` to be vulnerable.

Also note that an upgrade to a newer wallet does NOT mean that your seed phrase or private key has changed. Once wallets implementing seed-derived keys are released, you must still migrate funds to a freshly generated account to actually use the seed-derived key.

# "Released" versus "master" Monero default wallets

In GitHub, code which has not been released officially can still appear as the developers work. In this case, "master" refers to code that is still being developed and tested. It is possible to run this code as a wallet; however, it is not advised. 

If you have downloaded a version of the "default" Monero wallet, check which version it is labelled as. If it has a version number at all, it is a "release" version, which as of `v0.18.5.5` does not implement seed-derived keys and is thus still vulnerable.

The latest released version of the default Monero wallets is  `v0.18.5.5`.  Thus, consider every release before this to be vulnerable. Potentially, releases after this are also vulnerable.

It is likely that non-seed-derived wallets will be termed "legacy-wallets", and seed-derived wallets set as the default going forward. This means that future accounts within the Monero default wallets will be seed-derived-key wallets, but only if they are generated after the change has been made to the wallet software. We will have to wait and see what is included in future wallet releases.

# Conditionals Affecting this Exploit

This exploit is dependent on multiple conditions:

- A powerful computer must be able to compute private keys from public keys
- This must be detected before funds move and the chain is frozen
- The Monero community must hard fork to implement the freeze and agree that the solution to the problem is "proof of seed"

As conditionals increase, so does the possibility space of what can happen over time. Thus these conditionals are not necessarily all requirements, but give us a good picture of what is most likely given current knowledge.

When the proper fix for an exploit hinges on multiple conditionals it becomes harder to justify the fix, as with every step, something can go wrong.

# The Damage

Loss of funds of entire accounts. Potentially all private keys with exposed public addresses could be compromised, though it should be noted that this sort of attack is likely limited by time and resources of the attacker. This probably means that private keys will be slowly computed, one after the other, rather than all computed in a single instant.

# The recommended Mitigation

Move Monero funds from wallets which do not implement seed-derived keys to new wallets which do implement seed-derived keys.

Using the same account or seed phrase in another wallet is not enough, a fresh wallet should be generated and funds moved there.

# The timeline for implementing solution

This is unknown, as the nature of an attack is also unknown. Therefore, worst case should be assumed, and funds should be secured as soon as possible in a seed-derived-key wallet.

Check [[#Author Commentary]] for *opinions* (NOT FACTS) on timeline

# The risks of implementing solution

There are a few risks from implementing mitigation
- Moving funds may incur loss of funds due to mis-typing addresses or improper seed phrase storage
- Bugs in lesser-known wallets may surface, leading to loss of funds
- Confusion over non-polyseed or polyseed generated seed phrases may trigger panic, as the two seeds are not compatible. However the funds in this case would be safe.

**Overall the risks are deemed "*Low*" for migrating funds to a new wallet**

The greatest risk is likely losing funds transferring to the wrong address, so do some research and perform small test transactions before moving your entire amount.

# Severity

The author believes the severity here is *Low* due to the unlikely nature of a seed-proving mechanism ever being implemented to rescue funds, and the more severe issue of private keys being computed by a powerful adversary still existing after mitigation.

# Author Commentary

- This attack seems unlikely in the short term. A sufficiently powerful adversary would not compute Monero private keys, they would go for other more valuable targets. 
- It seems likely for now that a single key reversal attack takes minimally a few days, and probably closer to a few months. However the nature of the attack is unknown. **This is pure speculation on part of the author and should not be assumed as fact**.
- It should be noted that this mitigation **Still does not protect your funds from ECDLP solvers**. It simply sets up your funds to be rescued more easily should a widespread attack be recognized.
- Moving funds is low risk, but not zero risk
- To minimize risk of other wallets' poor implementation, consider splitting funds across multiple wallets. This does increase the chances of *some* loss of funds, in the case that one of the wallets has a bug. But it lowers the chances of *total* loss of funds.
- Given the fact that the current Monero gui has a working seed-derived private key mechanism on the `master` branch, it seems likely this will soon be merged into a release version. For many users, it may be simpler to wait until this release occurs, and move funds into a newly generated wallet within the updated version of `monero-wallet-cli`/`monero-wallet-gui`/`monero-wallet-rpc`
- In the event someone loses their funds, it may be difficult to prove the wallet fund owner didn't just send his own funds to himself and claim to be robbed by a powerful adversary. In this case they could potentially sell their own coins before a rollback 


# Important Terms
- **Legacy Account** - This is how non-seed-derived-key wallets are referred to within the official Monero wallet. In the master branch on GitHub, non-seed-derived-key wallets can be generated with the `--use-legacy-seed` command, but otherwise the master version (likely to be *some future release version*) will generate seed-derived-key wallets.
- **Default monero wallet** - Any of the three wallets `monero-wallet-gui`, `monero-wallet-cli` and `monero-wallet-rpc`. These are the wallets downloadable from `getmonero.org`
- **"on master"** - refers to wallet software in development, on the "master" branch of the wallet GitHub repo. These are not the same as "release versions", which are finalized code. 

# References
- `monero-project/research-lab` GitHub repo [issue #169](https://github.com/monero-project/research-lab/issues/169) 
- [NSA Press Release - "*NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems*"](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) 
- [Filippo Valsorda's reading of the NSA advisory](https://words.filippo.io/nsa-advisory/)  
