- Uses HTLCs
- Seems pretty straightforward
- allows tokens
- Details on process [from documentation](https://github.com/AthanorLabs/atomic-swap/blob/master/docs/protocol.md)
	- Alice and bob have `s_a` and `s_b` secret keys
	- XMR is locked in an account with `s_m` = `s_a * s_b`
	- Alice locks some ether in contract and stores public keys `P_a` and `P_b`
	- Bob publishes `s_b`, claiming ether
	- Now Alice knows `s_a` and `s_b` to claim XMR, and Bob does NOT know `s_a`.

- For transferring ether and tokens at same time, this is an idea i had:
```
/// setup transferfrom for someone (payer)

/// on payments, the marketplace pays some ether, as well as a signed tx wayyyy down in calldata --- wait nvm this won't work unless we have calldata copy which i dont think we do
/// tx signed by payer, has amount, timestamp and receiver and nonce 
/// any amount of ether is forwarded, along with set amount of tokens from signature (using transferFrom payers acct)

this allows ether and tokens to be sent together by simply sending ether
```
