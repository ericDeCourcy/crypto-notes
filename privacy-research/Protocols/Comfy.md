- https://comfy.inco.org/
- On Base Sepolia

### Questions
- [ ] What happens if a transaction fails but only the FHE can detect it? For example if i try to send too many tokens?
	- Appears that all transactions succeed in-chain. No reverts when attempting to send too much for example
- [ ] Is it possible for some actor to utilize approvals to send a zero-val transaction to another address and make it look like a legit transaction occurred?
- [ ] Why do transactions of less than 1 USDC seem to fail?
- #NFP_1
### Dapp
- At the top, you can mint dummy tokens - both USDC and "sheilded" USDC
- There's an "unshield" button which shows you your decrypted balance.
	- You have to sign a decryption request with your wallet
- **Sheilding:**
	- first makes you sign an approval
	- Then calls function `wrap` on `0xA449bc...` (cUSDC contract)
	- Then you have to sign a decryption request
- [ ] Security flaw that in dapp IMO #TODO 
	- One can see which "invalidators" are used...
	- Consider using UTXOs and "reassigning" them in the encrypted space
		- in storage - UTXO: {owner, amount}
			- --> Transitions to UTXO `{newOwner, newAmount}`
	- Note that transfers are publicly emitted events so tracing users is expected
	- if for KYC, they can simply KYC the offramps and onramps...
		- actually how realistic is this;
- [ ] I reached out to the Inco team about some weird behavior in the dapp and to ask about the reasons for revealing sender/recipient
	- #TODO check on this - Inco TG June 9 2025
### Addresses/Transactions
#### Base Sepolia
- [0xAF33ADd7918F685B2A82C1077bd8c07d220FFA04](0xAF33ADd7918F685B2A82C1077bd8c07d220FFA04)
	- This is the USDC token! 
	- This address is what's called when i attempt to "mint" confidential USDC
		- function `mint` just mints you some dummy tokens
	- Source not verified
- [0xA449bc031fA0b815cA14fAFD0c5EdB75ccD9c80f](https://sepolia.basescan.org/address/0xA449bc031fA0b815cA14fAFD0c5EdB75ccD9c80f) 
	- cUSDC (confidential USDC)
	- This address is whats called when i attempt to "mint" confidential cUSDC 
		- function `mint` appears to mint dummy tokens
			- also involves a "decryption request" which must be signed by your metamask... hmm
				- [ ] #TODO find out what this decryption request is
	- Source not verified

### Testing and analysis
- After running through about 30,000 blocks, the number of sends was recorded in two categories
	- A recipient who has only received from one other address, ever
	- A recipient who has received from more than one address
		- The result was about 10k of the first, and about 200 of the latter
			- This means that about 98% of addresses(!!!) are receiving from only one sender, and makes tracing trivial
	- [ ] Can probably improve scanner by subtracting single-sends when they are converted to multi-sends
	- [ ] Can probably improve scanner by implementing checkpointing so i can pickup scanning later on and add to the dataset
	- [ ] Can probably try detecting wraps and unwraps to flag the transactions which we can trace with certainty

### Helpful links
- [Base Sepolia Faucet](https://www.alchemy.com/faucets/base-sepolia) 
	- Requires you have ETH on Base to prevent spam