Seraphis a privacy-focused transaction protocol that doesn't specify concrete algorithms.

# Larger Rings
Seraphis enables larger ring sizes than RingCT. Monero rings are fixed at size 16 since August 2022.

#TODO how large can the rings be? Infinite? Entire chain dataset size?

# Outgoing view only wallets
Currently view-only wallets on monero show only the incoming transactions, but not whether those have been spent. 

This is a property of basically only being able to see one UTXO with a view key, so you can't see if that UTXO has been spent into another UTXO. #TODO verify this wording

#TODO verify this info. It looks like perhaps seraphis doesn't actually do this, and instead this is a product of FCMP+SA+L 

# New address scheme
[[Jamtis]] is the new addressing scheme designed for Seraphis. It isn't compatible  with CryptoNote addresses

# Relation to FCMP++
The github org hosting the FCMP++ stressnet code is `seraphis-migration`.

[[FCMP]]
 
