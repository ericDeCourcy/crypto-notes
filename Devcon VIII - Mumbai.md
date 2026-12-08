- evm.fast - autoresearch competition
- ELF
	- for formal verification
	- #whatdis
- LEAN 
	- #whatdis 
- Formal verification group chat on TG - [[NFP_36]] 
- Generally seemed like formal verification was a big topic
- `Tornado.cash` website is compromised 
	- #TODO verify how this is true - i think the claim was that the site is pwned by some three letter agency
- Companies/groups that interest me that had some presence here #TODO 
	- GnosisVPN
	- Ethlabs
	- ZeroShadow
	- Sigma Prime
	- Opsek
	- Crossbar
	- Decurity
	- Wealthsimple
	- Logos network
		- There might be grants or something #TODO followup

# Ideas
- Alerts should be used sparingly - they get ignored when there are too many
	- applies to stuff like popups or push notifications
	- if using them for security this is critical - users will disregard serious security issues if you spam them
- Tapered issuance burn
	- #TODO go find this discussion on ethmagicians
	- Basically the idea of playing with the curve of "staked percentage of eth versus staking yield" - there's an argument that decreasing the yield after a certain point creates better security
	- #TODO go understand this
	- Note that this is a controversial idea, so take it with a grain of salt
	- [`curve.detychey.tech`](curve.detychey.tech) 
- Moloch poem and article on coordination failure
	- https://slatestarcodex.com/2014/07/30/meditations-on-moloch/, 
- Is Monero's FCMP++ just doing what zcash has done? Someone suggested this, i'm inclined to disagree
- Solving the division problem in FHEVM 
	- how do we do that??? #TODO could make a good deliverable

# Companies, protocols, brands
- ZeroShadow
	- Wholistic security company
	- will help configure blockAid, hypernative and tenderly setups
	- helps in actual runtime security moreso than audits
		- #TODO is there some kind of name for audits, like "pre-security"
- Solar compiler
	- Autoresearched optimized compiler #TODO confirm this is accurate description
- Rareskills
	- Bootcamp in Sri Lanka
	- Didn't go
- Edge City
	- There's a whole community around this doing alt-living stuff
	- Longevity hub is a thing too
- Radicle
	- Decentralized github/git
	- run nodes and stuff
	- there's also a web UX for interacting with repos in a github-like way
	- #TODO link to example repo on the web ux
- Dabao 
	- Microcontroller manufacturer
	- Workshop on the dabao board, underpin's crossbar's hardware wallet
	- #TODO find name of chip
		- has both a Risc and ARM arcitecture on the same die
	- IRIS verification - uses infrared light to show the actual structure of the silicon die
		- super cool, but how practical is it? Supposedly prevents supply chain attacks on the actual hardware level
	- Crossbar had an IR camera at their booth to verify the die
	- ZKnox is an entity that is somehow related to this whole endeavor
		- #TODO understand the difference between zknox and crossbar
			- zknox.com
	- There's a dabao discord for understanding this chip
		- #TODO find this
	- `btchip` on github is the guy to contact. #TODO see the schedule for who this actually is
- Ruma app
	- for LATAM payments 
	- app.ruma.live
- Keycard 
	- Heard about this cold wallet which uses credit card sized cards n shit
	- [keycard.tech](keycard.tech) 
- Vizor app
	- ZCash wallet
	- Got some free ZCash on 
- Freedom browser
	- https://freedom.baby/
	- uses swarm and IPFS
		- #TODO what exactly is swarm?

# Terms
- EIP-4527
	- #whatdis 

# Tools
- swiss-knife decoder
	- [[calldata.swiss-knife.xyz/decoder]]
	- Luiz from OpenZeppelin used this in his presentation on DAO/governance hacks

# Random stuff
- My phone autocorrected one of my notes to say "Vitamins" instead of vitalik. You are now vitamins, mr. buterin
- I recommended Jojo's bizarre adventure to a guy from 1inch. I was amazed he hadn't heard of it

# Vibes 
This one is tough for me to write about. There were lots of indian students there, looking for their break into the tech sector or looking to learn something. Additionally lots of the "big names" that i've seen at previous conferences - influential people in the space - weren't present. Not "most" or "the biggest", but many people i was looking forward to seeing weren't there, at least as far as i was aware.

The conference venue was smaller than previous devcons with less side events going on. 

Nobody was really hiring, save for one or two companies. Many, when i asked, gave me a disappointed look as if to say "sorry but we really aren't hiring right now". Thats all fine and dandy. But it seems the tech sector is still contracting.

The meta seems unchanged. We're still talking about scaling, privacy, and zk stuff. But who is using it? It seems that the users have dwindled down, and the space has basically stopped advancing when it comes to how people are engaging with crypto. The devs are pushing forward cutting edge and progressively more niche topics like new flavors of zk stuff, highly optimized compilers and post-quantum encryption. They're thinking about the long term.

There seems to be a gap between "what users want" and "what crypto is about" and "what devs are building". To give a succinct answer for each thing.
- **what users want:** To make money. They want to get rich like the early crypto guys
- **what crypto is about:** This is far harder to answer. Some people have utopic visions, desires to ascend the current state of being. Some people want to gatekeep, not allowing new "corporate" views in. Some people want the opposite, they want to onboard corporations. Some people are just chasing the latest tech trends and want to integrate those. 
- **what devs are building:** Either the latest tech trend or some niche cutting edge solution to a problem that doesn't yet exist. Problems that don't yet exist: powerful quantum computers, too many users to scale the chain, institutions. 
	- Don't get me wrong here. Infra is important; it paves the way for where we go from here and what we're able to do. Standing on the shoulders of giants and all that. But i can't help but feel that we're sticking our heads in the sand a bit. Its like a game of chess, and we're either playing the exact next move or for the move 10 steps from now. There's a sweet spot of planning around a move 2-3 turns into the future that i think we're missing

Generally i was disappointed by western attitudes towards indian folks. There was some elitism that surfaced in sub-perceptible ways. The siloes were incredible and tangible. Indians socializing with indians, and foreigner socializing with foreigners. The intermixing was sadly scarce, and its such a shame because India is a very special place within the global south. The rates of poverty and median income are that of a 3rd world country, but there is a quickly growing a motivated tech sector that is hungry to get involved in crypto. The solution here may be deceptively simple-*seeming*: elevate indian voices more. Welcome them into the community. I hope the ethereum and crypto community as a whole can try again here, as India is ready to join us. One thing i will note is that of the indian students i spoke to, many of them seemed far more interested in "tech" than in crypto specifically. So perhaps there's an education gap here. Maybe there's a need to cultivate a community in india that focuses on crypto specifically before we attempt again. 

When i first got into crypto, one strongly motivating factor was equity, in the global sense. I envisioned a world where an anonymous profile online could do good work and earn a western salary, regardless of where they were from. I actually pictured India, specifically, in my mind, thinking that it could be a lifechanging opportunity for many indians. That was what web3 and borderless payments could promise. I still think that opportunity is out there! But i'm saddened to see that in the 8 years since i've been in crypto, we haven't really moved forward on this as much as i had hoped. Change is slow i guess.

# Reading list
- [Minotari investment thesis](https://x.com/dhcfund/status/2080411225259962698)
- Monero investment thesis #TODO find link for this, from same guy as minotari writeup
- [Articles from @preegee on incentive alignment](https://x.com/preegee/articles)
- [Vitamins (Vitalik) - Digital Minimalism](https://vitalik.eth.limo/general/2026/10/31/digital_minimalism.html) 
 
# People
[[NFP_32]]  