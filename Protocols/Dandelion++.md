- According to [moneroleaks.xyz](https://moneroleaks.xyz/), dandelion transactions are not encrypted and are passed from node-to-node until they are broadcast. 
	- [ ] #OpenQuestion is it possible to disrupt Dandelion by simply broadcasting all transactions which come to your node? might reduce privacy somewhat
		- *However, the Dandelion++ protocol has weaknesses, including that is based on probability: a node has a certain percentage chance it will act as a stem node and forward the transaction to just one peer. The rest of the time, it acts as a "fluff node" and broadcasts the transaction to all of its peers. An attacker can exploit this: when he receives a transaction from a peer, he can query other nodes for the transaction id to "find out" if the previous node was in the stem phase or the fluff phase. If, after a delay, no one has the transaction, the attacker knows the transaction is likely still in its "stem phase." That information allows for further analysis: if we are still in the stem phase, then the prior node was definitely not a fluff node. It was either a stem node or the sender, which is data the attacker should not have.*
			- From moneroleaks.xyz
		- Seems like a good reason to run a node! 

- Routing transactions through Tor is baked into the monero protocol #Verify
- Malicious nodes, if they are the first to receive a transaction, can either drop it or record the IP. If they do not broadcast the transaction then they will be able to tell whether they were first to receive it, as nobody else will be able to broadcast it
- #OpenQuestion is it possible to select a trusted "first node" as your first point for broadcasting a transaction? This way you can be sure that your tx won't be dropped
- #OpenQuestion what are malicious node behaviors and how can someone spot them in order to get a node flagged as malicious
	- It appears nodes pick whether they will be "stem" or "fluff" nodes every epoch - if a node doesn't switch regularly it may be malicious
		- what about a node avoiding passing on transactions to either stem or fluff nodes next cycle. For example, a node ALWAYS forwards to a known "fluff" node
- #OpenQuestion what is an embargo timer?

# Reading
- [Arxiv - Dandelion++ paper](https://arxiv.org/pdf/1805.11060) #TODO read this