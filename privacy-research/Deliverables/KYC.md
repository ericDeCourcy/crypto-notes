## Open Questions
- [ ] What data needs to be known, generally?
	- [ ] Reached out to juan on slack DMs for his thoughts. #TODO follow up
	- [ ] Where does this data go?
	- List of potential Datum
		- Name
		- [ ] Age
			- [ ] what apps might need this? What are the age thresholds
		- Country
			- State (in USA)
		- [ ] Amount transferred - what are some threshold amounts that are common?
- [ ] What KYC Apps are out there
	- [ ] Verite by Centre/Circle
		- "open standard to verify KYC using ZKPs, integrating with wallets and smart contracts"
- [ ] What is the "state of KYC" currently?
	- [ ] #TODO what does this question even mean? LOL
- [ ] What is the flow of data in a KYC App?
	- Identity verification - ex. ID scans plus face scan
	- Address verification - ex. utility bills
	- Risk assessment - check if user is from high risk region, has criminal history, has odd financial behavior, or is a "politically exposed person" (PEP)
- [ ] What is the user flow for KYC?
- [ ] Is there a good way to get a KYC-layer built into our wallet offerings?
- [ ] what triggers need for KYC?
	- converting fiat <> crypto
	- needing invoices from suppliers - trading goods 
	- collecting user data 
		- #TODO why? 
		- From source (1):
			- "***Do you collect user addresses?** Collecting physical or digital addresses implies handling sensitive data, making KYC critical for user security and compliance.*"
	- High-value transactions
	- cross-jurisdiction users
	- custodial services - holding funds for users
- [ ] What are the rules/laws that we need to follow?
	- [ ] FATF
	- [ ] W3C DID standard
	- [ ] Crypto Travel Rule
	- [ ] EU 6AML directives
	- [ ] EU MiCA
	- [ ] US Lummis-Gilibrand

## Notes
- Crypto applications often avoid KYC on the basis of not dealing with fiat transactions. However this comes with regulatory risk
	- from source (1)
- Re-usability of zk KYC proof means that users can use multiple platforms without having to re-submit their personal information
	- from source (1)
- KYC is not needed for self-custody wallets - things like metamask. It's needed once you interact with an exchange or something
#### zkMe
- uses zk Identity Oracles for re-usable KYC verification
- zkMe claims that *"at NO point in the due diligence process does ANY party (no regulator, no company, no shady 3rd party “data processor”, not even zkMe) have access to ANY personally identifying information"*
	- source (2)
- [zkMe contracts github repo](https://github.com/zkMeLabs/zkme-contracts)
- [zkMe DID method spec github repo](https://github.com/zkMeLabs/zkme-did-method-spec) 

#### Sismo
- [a thread on twitter about how SismoConnect works](https://threadreaderapp.com/thread/1646492614995374080.html)
	- All links at bottom of page to `...sismo.io...` appear dead. 
- Appears that it may have shut down. 
	- [blog post confirming it has shut down](https://ethdaily.ghost.io/sismo-winds-down-attestation-protocol/?utm_source=chatgpt.com) 
- [Sismo badges github repo](https://github.com/sismo-core/sismo-badges)
- Relies on Poseidon Hashes and ECDSA signtures on the BabyJubJub curve
- Hydra S1 proving scheme
	- [ ] #TODO #OpenQuestion what is Hydra S1? Just saw this mentioned

#### EU Travel Rule
- "*If a self-hosted wallet owner sends or receives more than EUR 1000 to or from their own wallet using a CASP, the CASP will need to collect proof that that customer controls the self-hosted wallet.*"
	- From source (7)
	- [ ] #TODO what does this mean? How does the CASP collect proof that the customer controls this wallet?
#### Regulatory bodies
|Country|Regulator / FIU|
|---|---|
|🇺🇸 USA|**FinCEN** (Financial Crimes Enforcement Network)|
|🇪🇺 EU|**National AML authorities** (and soon, the **EU Anti-Money Laundering Authority (AMLA)**)|
|🇬🇧 UK|**FCA** (Financial Conduct Authority)|
|🇨🇦 Canada|**FINTRAC**|
|🇸🇬 Singapore|**MAS** (Monetary Authority of Singapore)|
#### KYC providers (from chatGPT)
| Provider                              | Known For                                         | Clients / Use Cases                                                                       |
| ------------------------------------- | ------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Jumio**                             | Biometric ID verification, liveness detection     | Binance, Coinbase, Kraken                                                                 |
| **Onfido**                            | Fast ID checks + facial recognition               | Revolut, Bitstamp, Bitfinex                                                               |
| **Sumsub**                            | KYC/AML stack for crypto exchanges & DeFi         | Bybit, OKX, Huobi, TON                                                                    |
| **Trulioo**                           | Global identity database coverage                 | eToro, Crypto.com                                                                         |
| **Shufti Pro**                        | Modular, fast onboarding + PEP/sanction screening | KuCoin, Paxful, Gate.io                                                                   |
| **IdentityMind** (Acquired by Acuant) | AML background checks + behavioral risk           | Used by regulated fintech & ICOs                                                          |
| **Civic**                             | User-controlled identity (Web3 focused)           | Used by some DeFi projects                                                                |
| **Veriff**                            | High-res facial verification, selfie checks       | Blockchain.com, Binance                                                                   |
| **KILT Protocol**                     | Decentralized credential issuance (Web3)          | Used by Polkadot-based dApps                                                              |
| **zkPass / PrivadoID / Sismo**        | Privacy-preserving ZK-based KYC alternatives      | Not widely adopted for full legal compliance yet, but used in sybil resistance/DAO access |

#### AMLCrypto.io
- Tracks AML "likelihood" with a few key metrics:
	- Links to scam/hacker addresses
	- Links to mixers
	- Use of nodes in bad geographic areas
	- Transaction history/volumes

#### Privado ID
- Used to be PolygonID
- Users are issued credentials from trusted issuer nodes
- credentials are encrypted according to the user's keys
- users can generate zk proofs client side

#### zkPassport
- Scan your passport with your phone then generate proofs for specific data
- [[Noir]]/[[Aztec]]
	- https://aztec.network/blog/zkpassport-case-study-a-look-into-online-identity-verification
- allows verification of passport data 

#### zkPass
- A secure 3 party TLS is created between user, zkPass node, and some https server providing data
- a zk proof is generated to prove some requested aspect of the data
	- generated inside a TEE
## Leads
- Oasis Network / Ekiden - From ChatGPT - they run KYC logic in secure enclaves and only publish attestations
- zkPass
- zkPassport
- zkEmail
- [zkKYC](https://www.zk.me/zkkyc) 
- Quadrata soulbound NFTs
- Civic Pass - onchain access control
- Iden3
- Polygon ID - made by polygon labs
	- Now known as "privado ID"
- Bright ID
- Proof of Humanity
- Bank Secrecy Act
- USA PATRIOT Act
	- imposes KYC on financial institutions
- Anti-Money Laundering Directives - in the EU
	- Apparently these differ by member state
- "SAR"s which are basically suspicious transactions that financial institutions need to report. Juan says that they're for over 10k USD transfers
	- Might we need to consider how to flag "large transfers" without revealing the value of such transactions
- zkProof Request Language - protocol for apps to request specific private attributes within Polygon Id framework 
- Sismo - potentially a competitor to zkPass
- zkSync ID

## Sources
1. ["KYC Explained: Securing your identity in the web3 world" by zkMe](https://medium.com/@zkMe/kyc-explained-securing-your-identity-in-the-web3-world-8cc2a4b47f15)
2. ["Why zkKYC Stands Out: The Superior Choice Among KYC Providers" by zkMe](https://blog.zk.me/why-zkkyc-stands-out-the-superior-choice-among-kyc-providers/)
3. ["Web3 KYC Game-Changer: zkMe’s Reusable Identity Verification" by zkMe](https://blog.zk.me/web3-kyc-game-changer-zkmes-reusable-identity-verification/)
	- #TODO read this
4. ["Blockchain identity platform Fractal ID suffers data breach" on CoinTelegraph](https://cointelegraph.com/news/blockchain-identity-platform-fractal-id-suffers-data-breach?ref=blog.zk.me)
5. ["Introducing Polygon ID, Zero-Knowledge Identity for Web3" by Polygon Labs](https://polygon.technology/blog/introducing-polygon-id-zero-knowledge-own-your-identity-for-web3)
6. ["Privado ID spinoff takes identity control solution beyond Polygon" by Cointelegraph](https://cointelegraph.com/news/privado-id-self-sovereign-identity-control?utm_source=chatgpt.com)
7. [Discussion of the EU Travel rule by 21Analytics.ch](https://www.21analytics.ch/travel-rule-regulations/european-union-eu-travel-rule-regulation/) 
8. ["FATF Travel Rule in under 5 minutes" by 21Analytics.ch](https://www.21analytics.ch/blog/quick-guide-fatf-travel-rule/) 
9. https://natlawreview.com/article/fincen-proposes-to-extend-recordkeeping-reporting-and-identity-verification
## Images
- (table comparing zkMe and other KYC solutions)[https://miro.medium.com/v2/resize:fit:1400/0*nQeCStUFQbofegIV]