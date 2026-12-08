# Tokens
- SPL token standard
# Execution
- parallel execution is possible by defining which programs/accounts ( #TODO use correct terminology here - is it programs, accounts, or both?) the transaction touches. Two that don't touch the same stuff can execute in parallel

# Chain design
## Fee model
- Instead of gas, there are compute units. 
- Each program/contract has its own fees that adjust to their popularity. Creates "localized fee markets"
## Programs
- Programs are basically contracts
- Programs are upgradeable by default
	- The **upgrade authority** can do said upgrades


# Development
- Use Anchor - this is *the* dev framework 
- contracts are written in rust
- A user's account is a program, and the program will need access control to prevent random people from transferring your funds elsewhere