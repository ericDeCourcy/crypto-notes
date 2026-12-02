- #TODO how often is it that the same transaction is present in rings in quick succession? For example, imagine this scenario:
	```
	Alice recieves some monero. She wants to mix it around so that it is harder to trace. She decides that sending it to 3 new addresses (sending it to herself 3 times) ought to work well.
	
	TX 1: 
	Original_UTXO + 15 decoys --> New_UTXO_1
	
	TX 2: 
	New_UTXO_1 + 15 decoys --> New_UTXO_2
	
	TX 3: 
	New_UTXO_2 + 15 decoys --> New_UTXO_3
	```
	- It seems like if these transactions happened in quick succession (within the same hour) PLUS all the decoys came from outside this range, it could be fairly clear what is happening. 
	- Tracing could be complicated if `New_UTXO_X` is ever used in a different transaction as a decoy 

# Vulnerabilities
Ring signatures are frequently cited as vulnerable to de-anonymization. 

- "EAE attacks" - detailed in [this youtube video](https://www.youtube.com/watch?v=iABIcsDJKyM&list=PLsSYUeVwrHBnAUre2G_LYDsdo-tD0ov-y&index=10) #TODO watch this video
- Breaking during chain re-orgs - detailed in [this youtube video from "Breaking monero"](https://www.youtube.com/watch?v=6CVcirD90pg&list=PLsSYUeVwrHBnAUre2G_LYDsdo-tD0ov-y&index=5) #TODO watch this video
- Statistical analysis
	- Ring poisoning - where most of the members of a ring are known by some attacker, allowing them to reduce privacy of the unknown members
	- Associated addresses within a ring - spends grouping funds together can create problems - multiple different UTXOs belonging to the same individual, when spent together in a ring, can create problems


## Decoy Selection
- Decoys are picked using the gamma function with predefined parameters alpha and beta, applied to a log-gamma distribution 
	- #TODO learn what this function is
- [10 block decoy selection problem](https://www.getmonero.org/2023/06/08/10block-old-decoy-selection-bug.html)
	- This is an old bug, but basically there was an issue where you could spend a 10-block-old UTXO, but 10-block-old UTXOs could not be selected as decoys in a ring. So it became (more) obvious who was the spender
- [[NFP_34]]
# See also
[[FCMP]] 