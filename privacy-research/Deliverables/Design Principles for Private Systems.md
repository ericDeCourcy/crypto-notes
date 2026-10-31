> Goal of this deliverable is to identify a few design principles, their tradeoffs, and potentially compare and contrast their usage to monero. We should also note in which environments these design principles are necessary. We can also touch on OZ confidential contracts to see if these principles are implemented.

Ideally this research project **can be used both as a presentation/talk and as a reference when auditing private systems**

### Principles
1. Do not touch the same data location more than once
	- In the Comfy private token system, one can track balance changes to someone's address by looking at the associated mapping location for that balance
		- The solution here is basically to use a UTXO model, but even then we need invalidators, we cannot mark the UTXO as spent because that reveals spends
			- Monero solves this using key images - deterministic only if you know the private key associated with the UTXO 
	- Ex: Using your current balance as a withdrawal input implies that you are withdrawing your entire balance
2. Spender/Sender separation
	- Whoever sends the transaction may be implied to know about something about those transactions
	- Implementing a simple permit may help to solve this, but note that decrypting the permit should not be done in clear-space because this pretty much reveals the spender anyway
3. Don't use single accounts
	- Basically, monero uses sub-addresses
		- This is more helpful for de-linking off-chain components, which is important to think about
			- [ ] #TODO where might other private systems have offchain components? More than just exchanges sending info. Perhaps even providing your address to a payer could leak info... hmmm
	- #TODO does this actually differ much from (2) ?
4. Make execution paths have same amount of FHE ops, and make branching otherwise match 
	- execution path leaks can indicate certain behaviors. Make execution paths appear the same to confuse
	- [ ] Are the OZ contracts doing this?
	- general thing to look for seems to be `FHE.select()` and make sure that the use of `if` is careful not to release new information
5. sensitive info is leaked at the boundaries of private systems - when they convert private info to public 

### Things to explore
- [ ] List the properties of monero and what they do 
	- Bulletproofs prove that a transaction occurred without revealing its value
	- Dandelion++ obscures what IP address a transaction originated from
	- Ring Signatures - allows one party to generate a signature given multiple public keys, such that the signature looks like it could have come from any of the keys
		- [ ] How to emulate this behavior within a smart-contract setting? 
			- BLS signatures, those these are interactive meaning that multiple parties need to participate... so this may be less feasible. Sharing information means that those within the signature set will know who the info came from