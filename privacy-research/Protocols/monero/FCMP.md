*FCMP stands for "Full Chain Membership Proofs".*

The [github for the currently-in-development FCMP implementation](https://github.com/seraphis-migration/monero/tree/fcmp%2B%2B-stage) 

FCMP is a fundamental change with how monero transactions work. Monero transactions use [[ring signatures]], which means each output is spent by one of sixteen members in a ring. FCMP gets rid of this and instead monero transactions prove that they spent a UTXO that exists somewhere on the blockchain, without revealing which one.

FCMP relies on ZK-proofs. #TODO understand how those are used better.

#TODO is this above explanation right? I feel there may be some confusion between *UTXOs* and *signers*. Whats the deal here? 

#TODO where is the github branch or issue or PR which introduces FCMP?

#TODO will FCMP be compatible with "old" transactions? What other changes are implied or forced by FCMP integration?

# Two proposals
According to [this blog post on getmonero.org from april 2024](https://www.getmonero.org/2024/04/27/fcmps.html), there have been two different proposals for FCMP.

1. FCMP using [[Seraphis]], which changes the format of keys and transactions
	- **As of November 2026** it appears that Seraphis has been abandoned, with approach #2 here being favored
2. FCMP with spend authorization and linkability - AKA "FCMPs+SA+L" or "FCMP++s". This doesn't require a migration to Seraphis
	- Opens up possibility of *Transaction Chaining*, which allows signing a transaction which spends a previous transaction, before that spent transaction is actually mined onchain
		- Could enable certain layer-two designs for Monero 
	- Outgoing view keys
		#TODO move this items into "Features" section
	- Forward Secrecy - According to article, this means that an adversary with a quantum computer cannot break the privacy of the protocol
# Advantages over Ring Signatures
- Ring signature anonymity set of 16 is reasonable enough to trace, especially if there is only "one hop"
- Decoy selection in ring signatures can leak info
	- The decoy selection algorithm may leak by observing decoys #TODO how big of an issue is this? How are decoys selected
		- Note to self: probably not that important as these will soon be deprecated. May be interesting for privacy studies
- [[Ring Signatures]] 
- Could potentially speed up sync times. Don't really understand how just yet #TODO
- Allows for transaction chaining better than ring signatures. This could enable rollups in the future
# Features

## Curve Agnostic

FCMP++ is "curve agnostic"

## Linkability Tags
Analogous to key images in ring signatures - these are unique and deterministic per UTXO. So double-spends can be easily detected

## Generalized Bulletproofs
Monero already has been using [[Bulletproofs]] for spend amounts

#TODO what does the word "generalized" mean here - why is this important?

# Stressnet

As of Nov 27, 2026, there is the Beta v3 Stressnet where FCMP is being tested. Beta v3 network forked from monero testnet on Oct 5, 2026 (block 3102800)

# See also
[[Seraphis]] 
[[Carrot]] 
[[Monero]] 
[[Elliptic Curves]]
# Links
- [*Full-Chain Membership Proofs Development* by Luke "Kayaba" Parker, April 27, 2024 - getmonero.org](https://www.getmonero.org/2024/04/27/fcmps.html) 

# Open Questions
- [ ] What does the migration to 384 bits entail?