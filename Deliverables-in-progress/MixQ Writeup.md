#TODO ref [[private dex standard]]

# What is this?
It is a private dex design, which obscures everything except which prices are being traded at.

This dex design differs from other existing ones in that it obscures which tokens *an specific user is swapping*. 

The goal of this design is to de-couple actions from users while retaining private amounts. The design leverages time delays, decoys, and mixing of intents to hide user actions.

It is necessary to implement time delays so that market information cannot be easily used to determine user behavior. For example, if it was known that the liquidity in some market is `X`, it may be possible to know how much some user deposited or how much they have in their wallet

# User flow
0. A user deposits assets into the protocol. These assets are stored in the treasury, and a UTXO is created with the user set as the owner. 
1. The user wants to swap USDC for WETH. They take a UTXO containing USDC, and craft an intent with it. The UTXO is consumed* and a pending Intent is created. The user may also create other decoy intents, with values of `0`, to obscure their transaction.
2. Mixing begins. The user and other users can freely mix pending intents. 
3. Once the Intent has had 10 unique mixes, it can be "opened". The intent is "opened" and the destination of the intent is made publicly decryptable. 
4. The destination assigns the pool and price. The destination contract is a fixed-price pool. The registry checks the pool exists, and if it does then it processes the opened intent.
	1. Processing the open intent means attempting to do its encrypted action, then creating a UTXO reciept
5. pending UTXO(s) are created and assigned the encrypted `newOwner` from the Intent. For good hygiene, fresh addresses should be used for new UTXOs.
6. Another round of mixing occurs, where pending UTXOs are mixed at least 10 unique times. 
7. Pending UTXOs can be "opened" after 10 unique mixes AND a 10 block delay. After opening, their `newOwner` is publicly decryptable
8. Once the owner is revealed, it is passed on chain, proven, and the pending UTXO becomes a regular UTXO with a public owner.

*\*The UTXO's amount is decremented. UTXOs may be re-used*

# Design

## Pools
A pool is a contract where two tokens can be swapped at a fixed price. This makes the FHE math much easier, trust me.

Using a tick-math-like setup, the pool is linked to the next highest- and next-lowest-priced pools for that pair as well. This way, if liquidity is exhausted, the protocol can feed unfilled requests to the next best-priced-pool.

*this was the original idea, but i think by having multiple pools linked together, it will be easier to identify trade direction and LP size. We should consider having pools be a single contract, with an array of different prices and stuff. Now idk, because the intent would need to be partially decoded to identify a starting price, no? Actually, it already was revealing the price by which pool it called. This may make much more sense. If we had pools with all ticks stored, we could leak the preferred price, and track what price assets are currently trading at. The intent could even have a "start price" and "finish price", and could be executed such that it attempts to trade at all prices in that range before returning. #TODO*

Pools are contracts because this protects against censorship from blacklisting addresses and the like. If there are many pools, then censoring liquidity becomes more difficult

## Pool Factory
The pool factory generates new pools given input tokens, and adds newly deployed pool contracts to the registry. Initially, the pool factory will be gated so that only admins can add new pools.

*If a single-price-per-contract architecture is chosen for these pools, then the registry will allow new price deployments for any given asset that has already been deployed in some other pool*
## Mixing
Mixing is a key part of the protocol, and is done fairly simply.

Mixing is done upon two different Intents or UTXOs are swapped, based on an encrypted boolean. This boolean is where the "optional" part of the mixing naming comes in - if the boolean is `false`, the values of the UTXO/Intent are unchanged, but it the bool is `true`, then all the values are swapped between the UTXO/Intent.

When two intents are mixed, their handles stay the same, but the values at those handles are swapped. If swapped, the Intent id stays the same, but the encrypted data stored at it is okay.

Mixing works safely because UTXOs/Intents encode their owners, so a UTXO will remain controlled by the same user, even if it is swapped and ends up in a new data location. Since all UTXOs and Intents are handled the same way, and more or less are deterministically processed, we don't need to worry about the individual UTXOs/Intents being locked into a certain memory location.

## Time delay
If market participants can learn about the state of liquidity in real-time, they can extrapolate information about user actions. By implementing mixing and time-delays, users cannot learn about the state of the market fast enough to act on this information. It also creates an opening for more transactions to occur before data is revealed, making the market data outdated and hard to trace.

## UTXOs
A UTXO is structured like this:
```
struct UTXO {
	euint32 amount;
	eaddress token;
	address owner; 
}
```

Note that both `amount` and `token` are encrypted. 

Whenever a pool interacts with an Intent, the `token` is checked. `token` value for a UTXO cannot be changed once created.

`amount` is also encrypted, but when Intents are created from a UTXO, `amount` is decreased by the Intent amount. This is a crucial invariant, UTXOs must decrease by the same amount Intents created are for. This also allows UTXOs to be spent multiple times, and allows for the creation of zero-value Intents (decoys)

## Decoys
The user interface will eventually support decoy creation. For now, it is expected users will create decoys as needed.

Decoys are really only needed in the Intent creation stage. Decoys will often be zero-value intents or intents with the wrong token.

Good decoys will target pools containing the same tokens, possibly even the same exact pools as each other. Good decoys will use fresh addresses as their UTXO destinations.

Users can create decoys by simply creating zero-value intents from UTXOs they control. They can also create wrong-destination UTXOs, where the `token` doesn't actually exist in the destination pool. This works because logic is enforced in the destination pool about the `token`. Note that the `token` value is always copied from the UTXO to prevent converting low-value assets into high-value ones.

## Fees
*Fees are not a high priority item to implement right now. For the first development iterations, we will avoid fees entirely and assume a fee-less structure*

Due to the nature of math in the FHEVM, fees are computed weirdly.

They are taken out of valid inputs, and transferred to a fee counter.

Once the fee counter hits the end of a fee epoch, they total the new fees.

The total supply of the LP tokens is made decrypable only to the approved Fee Manager address. The Fee Manager recomputes the `LP index` using the accumulated fees and the total supply of LP tokens. The index for that epoch is stored in an array, and fees are transferred to the treasury for storage.

When an LP deposits, their deposit amount and the deposit index epoch are recorded. The amount is a fixed amount of LP tokens; it does not rebase.

The deposit index epoch is recorded within the UTXO. Later, when withdrawing LPs, the user will recieve the same amount as they deposited, PLUS a bonus which represents their accumulated fees, as determined by subtracting the current deposit epoch index by the original deposit epoch index.

# Idea for censorship resistance
[[NFP_29]] 