See linked: [[What does privacy mean_]]

Bits of Entropy is a measure of how easy it is to identify or distinguish some data point from a large set.

"3 bits of entropy" means that there's a 1/8 (because 8 is 2^3) chance that some item is identified. Or rather, reducing anonymity by 3 bits of entropy means increasing the possibility to identify something by 8x, probably by removing 7/8 of the anonymity set from consideration.

Bits of entropy is not a perfect measure and should be used for comparison sake. It is blind towards data outside of some scope (for example, anonymity set of depositors into a protocol may help identify depositors easily, even if the protocol claims to have a high degree of anonymity/randomness).

Bits of entropy also is agnostic towards correlated data. For example time zone and time-of-access are highly correlated. Using the generalist "bits of entropy" style of discussion, time of access and timezone are considered completely independent. Bits of entropy may fail to account for the correlation here.

Bits of entropy is really useful for aggregation reasoning when discussing anonymity sets. For example, if one step adds 10 bits of entropy, then another adds 5 and another 5, there are now `10+5+5 = 20` bits of entropy. This is "aggregating" those bits.

### Definition
A "bit of entropy" means that now the possibility set is doubled.

1 bit of entropy means 50/50 chance something is what you believe it is.

3 bits of entropy means 1/2^3 = 1/8th chance something is what you believe it is

`bitsEntropy = log2(anonymitySet)`
