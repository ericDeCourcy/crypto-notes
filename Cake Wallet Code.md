*This page is for learning about the cake wallet project and examining its code*

# Notes
- The repo is written in Dart, for the Flutter framework(?)
	- It appears that by doing this they can unify the code for various build targets

### Key Derivation
- cake maintains a [polyseed library](https://github.com/cake-tech/polyseed_dart) separately on github
	- #TODO dig into this
	- Note that this is for seed derivation, but not necessarily for seed-to-public-key stuff
	- This repo is itself a dart implementation of [another polyseed repo](https://github.com/tevador/polyseed) 
- To get the key from the polyseed, it is optionally decrypted (the seed phrase may be encrypted with a password) and then it is hashed 10k times, with the outputs XORed together as per RFC 8018
	- #TODO where is RFC 8018?