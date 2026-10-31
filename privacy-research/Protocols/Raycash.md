This is on [[Zama]]'s stack

### Links
- [Writeup on AsyncWrapper](https://www.zama.org/post/asyncwrapper-an-anonymous-on-ramp-to-confidentiality-with-non-custodial-deposit-screening) 

### Two-step wrapping and spending
- wraps create encrypted UTXOs in an append-only list
- spending can spend multiple notes
	- if the address doing the spending matches the note's encrypted "spender", then the note's balance is set to `0` and those tokens get spent. Otherwise the note balance doesn't change
	- This allows you to incorporate decoys into your spends 
- There are batch-size minimums for "finalizing" a note
### Terms
- **Oblivious nullification*** - it isn't obvious if a note has been nullified
### Decoy selection
Its important that however decoys are selected doesn't leak any random data.

Apparently, you can set the decoy size per finalize. Considering that multiple UTXOs can be spent at once, does having variable amounts make sense?

#TODO dive into this more
- Perhaps we can look for single-note spends, then look for that same note within decoys later

#TODO in [this writeup](https://www.zama.org/post/asyncwrapper-an-anonymous-on-ramp-to-confidentiality-with-non-custodial-deposit-screening) they say they will cover decoy selection in another writeup. So, look out for that in the future

### Questions
#OpenQuestion 
- [ ] It looks like the amounts get stored in cleartext based on [this writeup](https://www.zama.org/post/asyncwrapper-an-anonymous-on-ramp-to-confidentiality-with-non-custodial-deposit-screening), is that true?
	- [ ] Does storing amounts in cleartext make the notes easier to trace and stuff?
	- Deposit amounts are infact in clear text because they are already traceable anyway (since ERC20s are used for depositing)