[[Bits of Entropy]]

### Content Outline
*Shoot for less than 10 items here*
1. Looking at precedent, hacks/vulns and general behavior
	1. SGX and other TEE vulns
	2. Token shutdowns, hacks, compromised keys, social engineering
2. What does precedent mean for the future or patterns of behavior...?
	1. Trust in humans, entities, Enclaves, is often violated, we should assume these things are high likelihood of having oopsies
		- Reference certora vuln matrix 

### {Working} Title + Subtitle
***What does privacy mean?***
*An analysis of privacy techniques and their tradeoffs with respect to the spectrum of privacy*
- [ ] What about: "***Privacy tradeoffs in "Private" tokens:** An analysis of the different choices in private token design and their tradeoffs*"
- This talk is attempting to elucidate the complicated nature of "privacy" and what it means and how to score your project on the spectrum of privacy
- [ ] "In this talk we will investigate different privacy solutions for EVM/Crypto development and compare the tradeoffs associated with them. We can look at the spectrum of privacy needs and investigate the "level" of privacy each technique or system provides."
	- [ ] #TODO if we do this, what privacy solutions will we investigate?
		- Zama/Inco
		- Cairo
		- ZKProofs
			- Noir
		- [[Oasis Rose]]
		- Monero
		- ZCash
- *Auditing Privacy*
	- *An analysis of different privacy techniques and their tradeoffs*
	- "In this talk we will look at different privacy techniques used within the blockchain ecosystem. We will compare and contrast them and attempt to elucidate the complex nature of what "privacy" really means in a blockchain context. We will examine real-world privacy related vulnerabilities, with a goal of arriving at a framework for assessing the soundness and capabilities of privacy systems." 

### ETHDenver talk submission
- See "Reciept" email from nov 11
- **Title:** "Auditing Privacy"
- **Description:** An analysis of different privacy techniques and their tradeoffs. In this talk we will look at different privacy techniques used within the blockchain ecosystem, and examine real-world privacy related vulnerabilities, with a goal of assessing the soundness and capabilities of "private" systems.  
  

**What is one key takeaway our audience should expect to learn from your session?**

There are lots of ways to "do" privacy, and most of them have caveats. We need to be careful!"
### Notes
- [ ] Are there ways to score "privacy" of a given system?
- [ ] Are there better words to describe privacy features?
- [ ] What sorts of behavioral patterns exist given some "private" feature? What assumptions can we make about a protocol given some privacy guarantee?
- [ ] What should users know to best protect themselves when dealing with some "private" system?
- In many private systems, there are different, discreet pieces of data that it may be desireable to conceal
	- EXAMPLE: we have an AMM for swapping tokens. We may want to conceal the amounts, or we may want to conceal which tokens are being swapped, or both!
		- Even if knowing which tokens are being swapped (because we have, for example, a single contract per pair) we may want to do a "transfer of `0` tokens" for the non-input token, just to obfuscate the direction of the trade
			- see [example in zama docs](https://docs.zama.ai/protocol/solidity-guides/smart-contract/logics/loop#obfuscate-branching)
- In a blockchain context, memory access can reveal information.
	- Accessing specific elements in an array for example can leak information. In order to obfuscate, it may be prudent to access all elements of an array, or to store all data in some structure and access the whole thing even when only needing a part of it.
- [ ] Temporal aspects of privacy - how long does information "matter" for - how long do privacy reveals last?
- In Zama, interesting privacy concepts come up
	- For example, all data "handles" which are used are in cleartext
		- This means that whichever handles are referenced to create new handles might reveal information about whats at those new handles
- In Zama, handles are write-once, which means they stay alive forever and accessible forever
	- Theoretically, it may be possible for someone to leak information over time 
- Inco's whitepaper highlights a difference between "anonymity" and "confidentiality"
	- https://github.com/Inco-fhevm/confidential-erc20-framework/blob/main/whitepaper.pdf
	- Anonymity: "*??? sent $100 to ???*" - this is how Tornado Cash works
	- Confidentiality: "Alice sent ??? to Bob" - this is how ERC7984 works

### From "mastering monero"
- Anonymity sets must be sufficiently large AND non-collusive
	- you can create incentives for non-collusion, such as mutually assured de-anonymization
- Key images and ring signatures require each other
	- ring sigs require key images because it is important to have all txs in a ring be unknown spent-status
		- this also adds to the anonymity set
	- key images require ring sigs... because... hmm maybe they dont, maybe ring sigs require key images
- Can we consider all private information as having an "expiration date" - either due to knowing enough information to back-compute it or knowing eventually how to break certain cryptography?
- Notion of "constrained" and "non-constrained" information
	- This is my term not from mastering monero
	- Non-constrained - a message of any size that is just a bytestring
	- constrained - a message of a specific size or containing specific information
		- ex: ERC7984 sends must be less than or equal to amounts that have been sent to them
			- Same with monero, outputs MUST EQUAL their inputs. BUT - outputs are obscured by ring sigs (for now). Therefore, outputs must sum to one of the ring sigs input sets.
	- non-constrained information is not necessarily more secure! This is because the anonymity set can be reduced. 
		- eg: you like to send really long text messages to your friend, while your friend is more brief. It becomes clear over time who sender "A" (you) and sender "B" are. 
			- This would be alleviated if message *hashes* were broadcast
- Ring sig rings need to be randomized in ordering. Basically it'd be real obvious and bad if the ring signature always slotted the "Actual" spender into slot 0. 
	- I thought that ring signature "ordering" didn't matter. The same way that `A * B * C == C * B * A`.

### TEEs
It seems that lots of protocols are solving the "privacy" aspect by using TEEs for private execution. Lets examine common patterns when it comes to TEEs and identify security issues.
- If everyone is running the same code in their TEE, anyone can observe chain state by using side-channel attacks against TEEs
	- [ ] Has Zama discussed why they don't want to use TEE's? Verify that this is actually true (that they don't use TEEs)
- One advantage of using MPC vs TEEs is that output can be proved via zk proofs or homomorphic computation
	- [ ] #TODO this came from chatGPT but makes sense. Think about it and verify
	- [ ] Seems that using a method like this to verify outputs would leak information
- [ ] #TODO understand [This research paper](https://petsymposium.org/popets/2024/popets-2024-0035.php?utm_source=chatgpt.com) investigating TEE smart contract platforms and how they broke them

- [ARS Technica article about TEEs kinda sucking](https://arstechnica.com/security/2025/10/new-physical-attacks-are-quickly-diluting-secure-enclave-defenses-from-nvidia-amd-and-intel/?utm_source=chatgpt.com) from **OCT 29 2025!** (recent!)
	- There's a vulnerability called "TEE.fail" - [tee.fail site](https://tee.fail/) 
		- "*The root cause of all three physical attacks is the choice of [deterministic encryption](https://en.wikipedia.org/wiki/Deterministic_encryption). This form of encryption produces the same ciphertext each time the same plaintext is encrypted with the same key. A TEE.fail attacker can copy ciphertext strings and use them in replay attacks.*"
	- TEEs don't come with strong guarantees about what they are actually good for
	- Physical threats seem to be one of the things that TEEs cannot provide assurances against
		- One researcher said "isn't that kinda the whole point of TEEs though??" (paraphrased)
	- mentions TEE.fail
	- Mentions that secret network has added patches to address "Wiretap" and "Battering RAM" attacks
		- [ ] #TODO does this mean that all block history prior to this patch is still vulnerable to such an attack? Or, potentially that any nodes running an old version are vulnerable? If the second question is true, how does the network validate whether or not someone is running a current node version or nah?
	- *"**BuilderNet** is a network of Ethereum block builders that uses TDX to prevent parties from snooping on others’ data and to ensure fairness and that proof currency is redistributed honestly. The network builds blocks valued at millions of dollars each month. “We demonstrated that a malicious operator with an attestation key could join BuilderNet and obtain configuration secrets, including the ability to decrypt confidential orderflow and access the Ethereum wallet for paying validators,” the TEE.fail website explained. “Additionally, a malicious operator could build arbitrary blocks or frontrun (i.e., construct a new transaction with higher fees to ensure theirs is executed first) the confidential transactions for profit while still providing deniability.”"*
	- "*The researchers showed that TEE.fail could extract the “Concensus Seed,” the primary network-side private key encrypting confidential transactions on the Secret Network. As noted, after learning of Wiretap, the Secret Network eliminated this possibility by establishing a [“curated” allowlist](https://scrt.network/blog/secret-network-security-update-intel-sgx-vulnerability-response) of known, trusted nodes allowed on the network and suspended the acceptance of new nodes. Academic or not, the ability to replicate the attack using TEE.fail shows that Wiretap wasn’t a one-off success.*"
		- [ ] #TODO does the curated allowlist just mean that now the ability to decrypt the entire network rests with a small group of actors?
- [Secret network blogpost from sept 30 2025](https://scrt.network/blog/secret-network-security-update-intel-sgx-vulnerability-response) about SGX Vulnerability upgrade
	- Wiretap and Battering RAM were the vulns
	- Mitigations:
		- Allowlist of trusted nodes
		- Rotated the network seed
			- [ ] #TODO does this actually prevent people from accessing previous data though?
- From the [secret network docs](https://docs.scrt.network/secret-network-documentation/introduction/secret-network-techstack/privacy-technology/encryption-key-management/consensus-seed-rotation?utm_source=chatgpt.com) :
	- "*However, if anyone were to gain access to {The consensus seed} they would have the master key to decrypt the state of the entire network.*"
	- "*It is important to note that the upgrade to consensus seed rotation does not change the state (and the consensus seed) of the network prior to the upgrade.*"
		- From a timeliness perspective, this effectively means that your data is private only until the next SGX vulnerability which leaks the network key is discovered
### T-mobile incident
Currently (Nov 2025) there is an ongoing incident on reddit with a T-Mobile former employee and whistleblower. He called out bad business practices and abuse from management while he was an employee.

T-Mobile used their ability as a telecom company to track down who he was from an "anonymous" reddit post

This sort of thing highlights that "trustworthy" actors with some degree of special access to information may still abuse this position of trust in discrete instances. You just have to be "worth their time".

Extending this - key managers or privileged roles within blockchain contexts may be compelled by governments, local laws, or simple bribery to leverage their position of privilege and expose private information. 

- [ ] One interesting question - is it better for exposure to be detected (public) or to remain private? #TODO 

### Terms
- "Trust minimized"

### Reading list
*Also see [[Reading List]]*

- [Zama HPU deep dive](https://www.zama.org/post/hpu-deepdive-how-fhe-operations-run-on-the-homomorphic-processor) - how the HPU does homomorphic processing
- [SGXonerated: Finding (and Partially Fixing) Privacy Flaws in TEE-based Smart Contract Platforms Without Breaking the TEE](https://petsymposium.org/popets/2024/popets-2024-0035.php?utm_source=chatgpt.com)
	- *"While previous analysis of TEE-based smart contracts have focused on failures of TEE itself, we asked whether other aspects might be understudied. We focused on state consistency, a concern area highlighted by Li et al., as well as new concerns including access pattern leakage and software upgrade mechanisms."*
- [Crust network homepage](https://crust.network/) - mentions file storage
- [Oasis Docs](https://docs.oasis.io/general/oasis-network/) 

### Privacy measures
*idea is that we can have a comparative measurement of "how private" something is via these criteria*
- Evidence of disclosure - how easy is it to know when private data has been disclosed
- Time-of-privacy - how long is it reasonable to assume information has remained private
- Anonymity set size
- Data range size - how large is the range of some possible value
- Cost-of-discovery - how much does it cost to reduce the anonymity set, data range or time-of-privacy
- Computational difficulty
- Privileged set size - how many entities are in the set of priveliged knowers, and what do they know?
- In FHE systems - the number of dependencies. We can represent a value in an FHE system as a summation of other values. How many independent summation parts are there

See Also:
- https://coveryourtracks.eff.org - see how difficult it is to trace your browser on the web
	- Read more about how fingerprinting works on [the about page](https://coveryourtracks.eff.org/about) 
	- Uses bits of entropy to rate your fingerprint score