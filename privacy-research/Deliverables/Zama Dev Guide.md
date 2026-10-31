Some functions in fhEVM may revert if given uninitialized values.

In the solidity environment, encrypted types are referenced by their "handles" which are basically pointers. 

For certain fhEVM functions, if a handle has not been initialized, either because the handle is `0` or has never been assigned to before, calls which include these handles may revert. 

For example, check out [the `not` and `neg` functions](https://github.com/zama-ai/fhevm/blob/45e57939aa61557b09c5e8ff53ce8a05386af6b6/library-solidity/lib/FHE.sol#L8207-L8293), which simply assume a passed-in encrypted value is an initialized handle. Since the handle is not initialized, it effectively is pointing to an unknown value in the encrypted space. It can either behave unpredictably or revert entirely when this is done.

Compare this with the fhEVM [`add` function](https://github.com/zama-ai/fhevm/blob/45e57939aa61557b09c5e8ff53ce8a05386af6b6/library-solidity/lib/FHE.sol#L183-L191). It specifically checks if `a` and `b` are initialized, and if not it creates new handles for them which correspond to the value `0`.

### Mitigation 
check functions in the FHE.sol library which are being used and ensure that they implement initialization checks. If they do not, ensure that you are enforcing a handle's existence before passing it into a function like this
