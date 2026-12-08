*This page should be periodically updated to reflect what I'm working on now*

# WIPs
### Monero physical "bills"
- [ ] Generate pub/private keypairs
	- [ ] Safely generate randomness
	- [ ] Safely generate public keys from randomness
- [ ] Safely print seeds 
	- [ ] Generate seeds via randomness on SBC
		- [ ] How to generate randomness... is this even necessary? Consider using USB to pass into SBC then pass to printer for first iteration and use airgapped pc
	- [ ] Test that seeds result in expected keys
	- [ ] Test scanning seeds into popular wallets via QRs
	- [ ] print outer viewing key sticker
		- [ ] get sticker printer machine for large-ish QRs
- [ ] Packaging
	- [ ] Waterproofing solution - search for small sealable plastic bags
	- [ ] Heatproofing - ??? How to go about this?
		- [ ] look into diff thermal paper
	- [x] Lightproofing

See [[Physical Crypto Bills]] 
### Revisit Zama handle mapper
- [ ] Run it again and get updated `.db`'s for tracing data
- [ ] See what contracts are new in the Zama field
### Monero Defi
- [ ] Push out Dia-powered oracle onto a chain and create chronjob to update it
- [ ] Push microstable fork onchain

### burner wallet multisig
- [ ] Define better how this differs from other wallets and what the goal specifically is

### Devcon summary tweets
Lets list 10 of the coolest things i learned at devcon
#TODO 
1. dabao board and the crossbar wallet - hadn't heard of this before
	1. its got the IRIS thing
	2. Its crazy expensive for the card rn
	3. Include links to the slides
2. Unicef fundraising...?
3. One-time-use addresses - how does this relate to XMR btw?
4. Decentralized github
5. Freedom browser
6. Paid ZEC shills were out and about

- [ ] Check out [[Devcon VIII - Mumbai]] for refresher
- [ ] Check out the talk recordings on youtube.
	- [ ] Go over the list of titles and get some vibes for what the big narratives were

# Not yet started

### Not-accepted Devcon talks
- [ ] Go find those proposals #TODO

### Local AI personal assistant
- Keeps me organized
- Ideally, can automatically run the "organization" prompt below
- [ ] Need to get big beefy home PC up and running
### Learn Solana
- Time to expand from just EVM things


# Reading shortlist
*Keep this to 10 or less items, prioritized*

# Organization

## Using Claude
Every now and then, scan all notes with Claude and find areas where we can improve...
#TODO Create a prompt for this
- Prompt should search for or include...
	- [ ] interconnections - find spots where knowledge is inter-related but not linked in obsidian notation. Have it suggest interlinks
	- [ ] depth of understanding - 0 to 5
	- [ ] number of TODOs - find regions of high density of TODOs
	- [ ] Create some kind of mind-map or knowledge map. Look for areas with lots of spurs that have been undeveloped
	- [ ] Look at git commits and see areas which have been updated very recently and which areas have not been touched in a while
	- [ ] Look at titles of notes and find any projects which have become deprecated in the last month or so. Any out-dated information
	- [ ] Ask the user to discuss what is interesting for him today

## Cleanup items
- [ ] [[Travel Journal]] is just some loose thoughts - these could maybe be filed away better or just removed altogether. For now its fine i guess