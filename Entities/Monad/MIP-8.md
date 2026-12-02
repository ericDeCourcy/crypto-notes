From [[Monad]]

Title: **Page-aware storage for the EVM**

[Monad blog post where they discuss how it works](https://www.monad.xyz/blog/mip-8)

Instead of loading single words, load 4KB pages (128 words each). However, there's a problem. Merkle-trie storage in Ethereum prevents words used by the same contract from being on the same page. So, instead, change it a little bit to put consecutive words on the same pages. 

This also meas that we need to write smart contracts differently. Mappings will randomly store words at separated pointers. We need to instead use arrays, and write smart contracts around them with the assumption that consecutive indices will be on the same pages.
