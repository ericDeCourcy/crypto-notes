In this blog post I will discuss different methods that can be used to trace monero. These are not secret, but they are not straightforward concepts to grasp. My hope is to accumulate them here in one place. 

Knowledge is power, and it can keep us safe. Identifying shortcomings of Monero is not only practical for users, but it allows us to begin discussing how to improve privacy overall. Again, these are not secret, so keep in mind that interested parties already know these techniques

This blogpost deals with hueristics, which don't automatically reveal a binary answer such as "This user sent these funds". Put together, heuristics can help build a case that some information is true. Statements like "There is an significantly above average chance that this withdrawal and this deposit transaction are related" can be made much more easily than "this withdrawal became this deposit".
## On Ring Signatures
Currently Monero uses Ring Signatures. This structure helps hide which *enotes* are being spent. 

Monero is scheduled to upgrade to Full-chain membership proofs (FCMP) which will eliminate Ring Signatures.

Ring Signatures are the reason many of these heuristics work, and once they are sunset this information will be out-of-date, except for other protocols also using ring signatures similarly.

# Tracing methods

## Poisoned outputs
#TODO 
- explain what this attack is
- estimate the feasibility, how much does this cost
- go into the decoy selection algorithm and see how effective this truly is
- what information does this help us understand
- how does churning affect this? How much churning is enough

## Malicious nodes
#TODO 
- Does Dandelion++ help solve this?
- what information can nodes glean?
- What about faulty node behavior? For example sending false txs and seeing the result

## Timing analysis

## Subaddress vs main address

## Social engineering/social data gathering

## Coinbase tracking


#TODO before publishing this, convert this list to something helpful for the reader
# Links and further reading
## Reading to do
- [ ] [Moonstone research "Crescent Discovery" tool](https://moonstoneresearch.com/products/crescent-discovery) - a tool which claims to be able to trace crypto transactions generally
- [ ] Breaking monero

## Reading done
- [x] [Moonstone research blog - "Tracelon Uses Crescent Discover for Their Monero Investigations"](https://moonstoneresearch.com/2024/07/17/Tracelon-Uses-Crescent-Discovery.html) 