### Links
https://www.railgun.org/
https://docs.railgun.org/wiki
https://docs.railgun.org/developer-guide
- [This article explaining how railgun privacy works](https://web.archive.org/web/20260108173423/https://medium.com/@Railgun_Project/what-is-crypto-privacy-how-railgun-can-help-7-privacy-tips-for-dank-degens-cce294c6fc70). Article has some "privacy pro tips" at the bottom 

### See Also
- Railway DEX ( #TODO go find a link to this)
- [EIP 197](https://eips.ethereum.org/EIPS/eip-197) - *"Precompiled contracts for optimal ate pairing check on the elliptic curve alt_bn128"*
- [EIP 198](https://eips.ethereum.org/EIPS/eip-198) - *"Big integer modular exponentiation"* 
- [railway wallet](https://www.railway.xyz/) 

### Code
https://github.com/Railgun-Community

### User endpoints
- `sheild()` - solidity function users call first to deposit tokens into the shielded set
- `transact()` - solidity function which does stuff with shielded tokens.

### Circuits
- There are 54 different circuits for different transaction types
	- Circuits can be combined, mixed and matched to achieve different actions

### Notes
- Posiedon hash is used for encrypting notes
- Stored in a merkle tree within the Commitments.sol contract

### Keys
- **Spending key** - Allows spending and other defi interactions 
	- These are generated along the [[Baby JubJub]] Curve. #TODO understand better what this means
- **Viewing key** - key that allows viewing of all private interactions; can be scoped to specific time windows
- Both Spending and viewing keys are embedded in the 0zk address, which makes it a longer address than a standard EVM 0x address 

### Trusted setup ceremony
https://docs.railgun.org/wiki/learn/privacy-system/trusted-setup-ceremony
- Railgun uses GROTH16 proving system
- Perpetual powers of Tau means that ceremony has infinite actors and only one needs to destroy their randomness for it all to be ok

### Broadcasters
- These are wallets that pay gas and submit transactions on your behalf. 
- They cannot see the details of transactions submitted through them.
- They use the "waku network" (waku.org )
	- This connects broadcasters to users and other broadcasters

### Private Proofs of Innocence
#TODO what are these? How do they work and what are the tradeoffs

### $RAIL token
#TODO what does this token do? How does staking work?
- Not a privacy token, just a governance token

### Special Railgun addresses
- "0zk" addresses that aren't visible on block explorers

### ZK Proof soundness
Once you've deposited in Railgun, you can use zk proofs to prove you own different tokens on blockchains and stuff. 
- [ ] #OpenQuestion what happens if you have nonstandard tokens, how does the zk proof handle cases like this?
- [ ] #OpenQuestion Can we check the zk proof constraints?

