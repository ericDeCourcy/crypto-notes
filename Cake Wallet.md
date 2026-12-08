*This page is for learning about the cake wallet project and examining its code*

#TODO add repo link
# Notes
- The repo is written in Dart, for the Flutter framework(?)
	- It appears that by doing this they can unify the code for various build targets

### Key Derivation
- cake maintains a [polyseed library](https://github.com/cake-tech/polyseed_dart) separately on github
	- #TODO dig into this
	- Note that this is for seed derivation, but not necessarily for seed-to-public-key stuff
	- This repo is itself a dart implementation of [another polyseed repo](https://github.com/tevador/polyseed) 
- To get the key from the polyseed, it is optionally decrypted (the seed phrase may be encrypted with a password) and then it is hashed 10k times, with the outputs XORed together as per RFC 8018
	- [RFC 8018: PKCS #5: Password-Based Cryptography Specification Version 2.1](https://www.rfc-editor.org/info/rfc8018/)
		- #TODO Read this
		- #OpenQuestion is there a new version of this specification? I see Version 2.1, is that standard? Are all projects using V2.1 or are some using like, V2.0 or something?