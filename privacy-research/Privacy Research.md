### Potential Deliverables
- [[Design Principles for Private Systems]]
- How to implement KYC while preserving privacy
	- [[KYC]]

### Reading list
- See [[Reading List]]
- See [[Private Tokens Reading List]]



- #NFP_3
### Topics
- #NFP_4
- ERC-7786 - message passing interface. Platform agnostic. Developed with input from EF. I should look into this #TODO 
- Contract interop - How is this managed? Why is it difficult? 
	- [ ] Why does Aleo not have this yet?
		- [ ] Aleo has proposed something to get there - how does that work?
- Private ERC20's
- Decentralized Identity
- Defining Privacy
	- [ ] What are the measurable aspects of privacy?
		- Anonymity set
		- Possible Data range
		- "Time of relevance" - how long "private" data stays relevant 
			- EX: Geolocation data is irrelevant a year from now
			- EX2: Health information is relevant depending on what it is, at least until the individual dies
			- Data may be more or less relevant over time than other data in its class for various reasons. Health data might be less relevant in the future if 
	- [ ] Why is privacy important? Alternative phrasing - what "bad" thing could happen that we are concerned about?
		- [ ] Compliance reasons - need to protect user data
			- [ ] but "why" is that needed? Legally and Ethically
		- [ ] Safety
		- [ ] Business Edge
			- Telegraphing big trades may move markets disadvantageously
			- Frontrunning may be a concern
		- [ ] Information may be dangerous
			- Military intelligence can get people killed
	- [ ] What data do we see people caring about keeping private?
		- Personal contact info (email, wallet address, physical address)
		- Healthy information
		- Photos/Videos of themselves
		- Messages/Call records
		- Financial information
		- Passwords, Credit card numbers, SSN's
	- #NFP_5

### Terms
_This section is dedicated to understanding and defining any new **and needed** terms for discussing privacy, and for comparing the effectiveness of different privacy mechanisms._
***The first two terms already exist** and are well-used. The remainder may be invented or not well-known and should be discussed/scrutinized*

- **Anonymity** - protecting WHO is doing some action, but not necessarily what that action is. Tornado cash protects WHO withdraws money, but the money flow is visible
- **Confidentiality** - protecting WHAT is happening. Protecting some data. Hash functions conceal WHAT some data is when it is hashed.
- **Anonymity Set** - "How many" different entities/data elements *could be* the one that someone is interested in. Example of anonymity set is all unused withdrawals of some denomination from tornado cash.
	- Tornado cash uses fixed denominations to implement anonymity sets. If everyone could choose their own values, then they would likely be in an anonymity of 1, and be trivially easy to identify.
