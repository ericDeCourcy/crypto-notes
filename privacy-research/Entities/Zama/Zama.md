- They have built a FHE coprocessor that works with EVM-compatible chains
	- Symbolic execution is performed on-chain, while real computation is done off-chain by FHE coprocessors
- When execution occurs on chain, a pointer to off-chain cyphertext results is published on-chain. The FHE coprocessor will then compute the needed data and store it at that pointer
	- [ ] #TODO #OpenQuestion #Bug check to see how these pointers are created - it is likely a hash, so check for collisions. Multiple chains are potentially used, so make sure that there can't be collisions from one chain to the next. 
		- [ ] Ensure something like chainID is included in the hash.
		- Note there may not even be a hash included here
	- #NFP_8
## Litepaper
Dang this here [Litepaper](https://docs.zama.org/protocol/zama-protocol-litepaper) is full of future plans. Not sure how often it is updated
### Future plans
- FHE ASICS!

## KMS Validators
- There are 13 initial KMS nodes
- Every epoch, the top KMS node (I assume by stake amount) is selected to run the protocol for the next epoch
	- Epochs are about 3 months
- The 18 genesis operators at the time of mainnet launch are:
	- FHE nodes: Artifact, Blockscape, Luganodes, P2P and Zama
	- KMS nodes: Conduit, DFNS, Etherscan, Figment, Fireblocks, InfStones, Layer Zero, Ledger, Omakase, Open Zeppelin, Stake Capital, Unit 410 and Zama

### Coprocessor
[[Zama Coprocessor]]

### HCU
[[Zama HCU]]

### ACL
The ACLs are different contracts that manage decryption privileges

Claude gave me [this address (`0xcA2E8f1F656CD25C01F05d0b243Ab1ecd4a8ffb6`)](https://etherscan.io/address/0xcA2E8f1F656CD25C01F05d0b243Ab1ecd4a8ffb6#code) as the ACL for mainnet ethereum 
### Steakhouse cUSDC Vaults
- Announced [in this tweet](https://x.com/zama/status/2067187076261421067) - alt [link to blogpost](https://www.zama.org/post/morpho-zama-steakhouse-launch-confidential-usdc-vault)
	- Steakhouse Confidential USDC Prime vault is for cUSDC holders to deposit into in Morpho
	- *"Position size, direction, and entry timing stay encrypted."* according to this tweet-post
		- #TODO validate these claims
	- Deposit via the zama app (app.zama.org) 

### Zama governance (DAO)
- Aragon DAO on ethereum
- Related to operations and actions involving the $ZAMA token
- [Here's a link to the Aragon page](https://app.aragon.org/dao/ethereum-mainnet/zama.dao.eth/dashboard?members=0xBc860b6a4C860C5424B84A056E53ACFb2C99a38F-setup&proposals=all) 

## Fee model
- *Deploying a confidential app on a supported chain is free and permissionless. Furthermore, the Zama Protocol does not charge for the FHE computation, instead charging for:
	- **Verifying ZKPoKs**. Each time a user includes encrypted inputs in a transaction, they need to pay a fee to the Zama Protocol to verify it.
    - **Decrypting ciphertexts**. When a user wants to decrypt a ciphertext, they need to pay a fee to the Zama Protocol.
    - **Bridging ciphertexts**. When a user wants to bridge an encrypted value from one chain to another, it needs to request it from the Zama Protocol and pay a fee.*

## $ZAMA token
- Lives on ethereum 
- is a [[LayerZero]] OFT
	- OFT is LayerZero "Omnichain Fungible Token"

## Non-EVM chains
- [[HyperLiquid]]
- [[Solana]]

### Links
- [Zama Bounty Program](https://github.com/zama-ai/bounty-program)
- [Zama docs](https://docs.zama.ai/protocol)
- [Zama fhEVM Docs](https://docs.zama.ai/fhevm)
- [Zama litepaper](https://docs.zama.ai/protocol/zama-protocol-litepaper) 
### Audits
- #NFP_9

### Design
- KMS (Key Management System) nodes hold part of the FHE key. We must trust that they are not colluding because if so, they can decrypt the entire private data set.
- There's an L3 Arbitrum... thingy ( #TODO better describe this) that Zama uses for data
	- Relayers submit decryption requests and return data back to EVM chains
	- users can run their own relayers to help with liveness in case their data isn't getting relayed
- #NFP_10
- **GATEWAY:** The central orchestrator of the protocol
	- validates encrypted inputs
	- manages ACLs or Access Control Lists
	- bridges cyphertext across chains
	- coordinates coprocessors and the KMS
- **[[HOST CONTRACTS]]:** 
	- Interact with encrypted data (handles)
    - Perform access control operations - maintaining and enforcing Access Control Lists for ciphertexts
    - Emit events for the off-chain components (coprocessors, Gateway)
- #NFP_11

## Staking
- ***When rewards are distributed, they are first split by role (coprocessors, KMS nodes), then distributed pro-rata of the square root of the stake of each operator within that group**. Rewards can be claimed any time, but the stake itself has an unbonding period of 7 days. Distributing rewards this way ensures that each operator gets rewarded according to the job they did, while avoiding concentration of rewards into a few operators only.*
	- #TODO consider, does this model concentrate wealth into the highest validator? Is there a better design that favors smaller operators? Or at least encourages staking on smaller operators
- Each network operator gets their own `OperatorStaking` contract instance

### Security considerations
See [[Security In Zama]]

### Writing FHE Smart Contracts
- The bit shift operator will automatically do a modulo by the size of the thing being shifted
	- If its a uint64, shifting by 70 means 70 % 64 ==> 6

### Open Questions
#OpenQuestion 
- [ ] If all encrypted values are in the same FHE system, does knowing the cyphertext and the plaintext allow someone to understand the encryption key? And thus be able to decrypt other values?
- [ ] Surely the MPC engine is not free to run - how does Zama recoup some of the costs of having an entire MPC setup running for encrypted values? is there some way to DDoS them or just grief their system?
	- Aryeh has mentioned that Zama wanted the standard for ERC7984 to be uint64 amounts due to computational concerns, so this idea has some legs
- [ ] What about relabeling certain handles to cause math issues? For example, re-labelling an `euint64` as `euint32`
	- According to chatgpt, that's not allowed:
		- *- FHEVM handles are structured bytes that include a **type byte** (among other fields like chain ID and version). So the system can detect when a handle is used with the wrong type. “Re-labeling” an `euint64` handle as `euint32` would conflict with the embedded type and fail checks. [GitHub](https://github.com/zama-ai/fhevm-backend/issues/429)
	    - *The SDK and on-chain APIs also require the correct **FhevmType** when you decrypt or verify inputs; mismatched types are rejected [docs.zama.ai+1](https://docs.zama.ai/protocol/solidity-guides/getting-started/quick-start-tutorial/test_the_fhevm_contract?utm_source=chatgpt.com) **
- [ ] Why does their [github repo reference starknet](https://github.com/zama-ai/fhevm/blob/main/docs/operators/operators-overview.md)?  
	