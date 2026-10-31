*for managing tainted funds*
- In the event someone transfers in tokens and then moves them around a bunch, how do we stop that and those addresses? What if they split funds or mix them?
- Need to decide FIFO or FILO for receivers of tainted funds.
	- FIFO means the very next tx they do, we consider tainted. So some legitimate user might get tainted funds, then the effect propagates into their next legitimate tx. Probably a bad idea to let it ripple out like that.
	- FILO means that we attempt to subtract from immediate recipient's balance, but then we run into the issue of if the user has already transferred funds, their may not be sufficient balance to cover it. But, i would imagine a legit user may not need those funds immediately and it would end the chain of users getting their balances deducted early
		- runs into serious issues if user doesn't have enough to cover rollback
- Using the same handles as the amounts transferred might be a good way to do this.
	- `allow(ROLLBACK_CONTROLLER)` on every transfer amt
- How does this work?
```
ROLLBACK algo
Assumes some coins have been transferred
X to Alice (Hacker!) -> Y to Bob -> Z to Clark
	X >= Y >= Z

Rollback up to X to alice and freeze alice.
	Rollback: 
	eUint _remaining = Y;  
	
	while(_remainining > 0)    //fuck this isn't allowed... would need to pause network and establish a fixed loop protocol. It would have to go down every transfer tree
	
	If(balance(bob) > _remaining)
	{
		_transferFrom(bob,alice,_remaining);
	}
	else
	{
		_transferFrom(bob,alice,balance(bob));
		_remaining -= balance(bob)
		// next it would go to either the last or the first person bob transferred to and try to keep getting remaining
	}

```

Alternative rollback algorithm:
- keep all handles in a merkle tree
- if needed, pause chain and revert to previous state of merkle tree.
- admin can subtract total supply from held assets to get hacker funds from right before a hack.
	- they may even be able to disburse the difference, privately, to users, if they have the handle
	- subtract supply from held assets because the hacker deposited base asset but that asset was never minted to them
	- admins may have to re-facilitate transactions afterwards to catch up to the previous state 

- implement a waiting pool when sheilding
	- sorry but we gotta AML ya