- have them install hardhat 2 
	- [ ] #TODO what command
	- [ ] #TODO can this work for hardhat 3?
- [ ] #TODO What is the goal of this workshop
	- Explain how Zama works
	- Setup an ERC7984 token
- [ ] Config variables
	- [ ] Infura API key
	- [ ] mnemonic
	- [ ] zama fhevm api key
		- [ ] #TODO This appears to be outdated and related to the hardhat config for the template project. So yeah... might need to document this with them
- Sepolia faucet https://sepolia-faucet.pk910.de/


### Materials to prep
- [ ] Instructions
	- make sure node is up to date using lts version
		- `nvm use --lts`
	- make sure hardhat is v2
		- `npm install --save-dev hardhat@^2`
	- make sure the `ZAMA_FHEVM_API_KEY` is set to some gibberish value
	- Get some sepolia eth
		- faucet link #TODO 
	- make a mnemonic
		- menomic link #TODO 

- [ ] Github repo for people to copy
	- [ ] Implement a simple github repo of ERC7984
	- [ ] Determine what to "force them to add" so they learn
	- [ ] Some extension challenge
		- Extend the code to be more private
- [ ] Links to learn more
	- Zama docs
	- Zama developer forum
		- https://community.zama.org/
	- Zama community channels list
		- https://www.zama.org/community-channels
### Slides
- allowances
	- from external, using 
- [ ] mention that OZ contracts is already imported
- go through the deployments and explain what each thing is doing
	- _update function
- discuss what deploying the token will do, and why the constructor has what it has
- Maybe, make some tests fail

### Open Questions to answer
- [ ] For mainnet, they will need an API key right?
- [ ] How does the gateway work?


### Workshop tasks
- [ ] Make totalSupply visible to the contract creator
- [ ] make totalSupply visible to everyone!
- [ ] Create a task that uses a handle for sweeping your entire balance (use the handle of your balance)
- [ ] Add OZ access controlled mint function
- [ ] There's a contract at {address}
	- [ ] get  the secret value, pass it to this NFT contract to mint your "secret hacker man NFT"
- [ ] extend token using other OZ libraries