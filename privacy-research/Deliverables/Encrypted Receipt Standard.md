Confidential protocols will often act asynchronously, and users will not be able to predict transaction outcomes due to lack of information. Users will need some way to know if their transaction succeeded and what the new state of their account is, without it being outwardly obvious to observers. Therefore, receipts will need to be generalizeable, at least within a given context. Lets think through an example:

# Thought exercise
Users depositing or trading with an AMM
- They will not know the state of the AMM before depositing. They may apply guardrails to their deposits or trades to prevent execution at a bad price
- They will need to know whether the trade executed and at what price
	- This itself may reveal information immediately, so a practical use case may link to an ecrypted receipt in the future (the concept being "we will tell you if your trade executed in X blocks")
- To outward observes, they should not be able to extract any information from the receipt. The same set of data elements will need to used for every receipt
	- for example, if a successful deposit returns "true, tokensOut, tokensIn" and a failing deposit returns "false", we can tell a failure versus a success

# Ideas
 
- standard for sending minimal messages and anonymizing communications standards
	- idea is to mix together all messages into a sender-less public pool. It will need to be minimal to be efficient
		- this probably already exists, just signed messages hurled out into the ether
	- is there a good way to log messages generated from transactions? Probably... hmm
		- perhaps - send encrypted id to user -> delay -> post encrypted message at:id (this hides association of values in zama/fhenix construct (acessing certain mem elements by users in response to messages)) - this can be built into it. This is good for async intents
		- otherwise, transactions can emit events with "signed" messages. They can be computed inside fhEVM and then revealed in events
	- [ ] This may already exist: Reading list
		- [ ] https://www.circle.com/blog/recibo-encrypted-messages-for-erc-20-transactions?utm_source=chatgpt.com
		- [ ] https://eips.ethereum.org/EIPS/eip-7627
		- [ ] https://ethereum-magicians.org/t/erc-stateless-encrypted-communication-standard/24554
		- [ ] https://eips.ethereum.org/EIPS/eip-3722
		- [ ] also check out OZ confidential contracts
		- [ ] https://github.com/6ygb/CAMM#refund-policy
			- This is the "refund policy" from the [[CAMM]] design