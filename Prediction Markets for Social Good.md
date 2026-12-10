*This page attempts to describe how prediction markets can be used for social impact*

# What features do prediction markets have? What value do they provide?
- Provide "accurate" information
- Can align incentives
	- Can show visible "stake" or "skin in the game"
- Can drive action towards outcomes
- Can provide trading fee revenue
- Provide a binary/measurable target; Defining "success" versus "failure"


# Incentive alignment
I believe that the different features of prediction markets can be wisely combined in order to drive socially beneficial outcomes.

For example, one could create a prediction market where one outcome is deemed "good" and one outcome is deemed "bad". 
`Will the Boulder food bank recieve donations greater than $10000 in 2026?`

Then, depending on who you are, taking either side of the trade can encourage net positive outcomes. For example
- You may bet $1M on "yes", then donate the $10000 yourself, securing a profit and still providing donations to the food bank
- You may be the food bank, and you can take positions in "no" which cost less than the difference between $10,000 and your current donation level. For example, if current donations sit at $5,000, you spend $2,000 on "no" bets, and in either case you guarantee some funding (either you recieve $5000 in donations, or you win money on that $2000). This is just a hedge, so it means if you DO get donations, you'll get less. But this way you pretty much get at least $2000
- You may draw more attention to the market and potentially attracting more donations. If you take "yes", you may be incentivized to make a small donation. Because donations are irreversible, added attention on the donation pool is likely to attract some funding regardless.

# Futarchy betting
From my dear friend, Claude: *Gitcoin and Filecoin ran a futarchy experiment for retroactive public goods funding. Anyone familiar with Filecoin's ecosystem could bet on project outcomes, rather than relying only on badgeholders' decisions*

#TODO dig into this - what happened?

# Conditional funding
What would this look like if we applied credit to it, and how much credit could we get?

Imagine a market allowing up to $10M usd of betting on the following:
`Will literacy rates in West Bengal increase by more than 5% if a $100k book donation program is performed?`

A charity-oriented prediction market platform can take a 1% cut of every dollar paid for bets (for example, by paying out `0.99 USD` for every correct bet) and putting 1% of the 10M market towards said program (1% of 10M is 100k)

Either betting on the success or failure of the program drives the program to happen. 

Potentially, a secondary market could be created, with no cap, betting on the amount of funding this market will receive, with a similar 1% cut. This would provide extra revenue and high degree of confidence in whether initiatives will hit their funding goals.

Unfortunately, in the unsuccessful case, funds would be returned to betters on the original "literacy rates" market, resulting in lost opportunity cost for their capital, and no books for the residents of west bengal :(

# Prediction markets to find valuable information
Imagine the following market: "Which city will be closes to where the next category 4+ hurricane makes landfall in".

This information could be leveraged to reduce the overhead associated with providing aid efforts. Networks and aid resources could be mobilized well in advance, before pricing surges come from the infrastructure damage incurred by a natural disaster.

However there's a pretty major downside here, which is **being wrong** and wasting resources preparing for an outcome that never occurs. **I dont have a good solution for this yet** 

#TODO think about this

I can't define it well yet, but there's something about "incentive alignment" here

# Prediction markets to fund the finding of valuable information

- picture a market where information collection might benefit some private company. For example an indicator of demand for a certain product or market saturation
- basically, the idea would be that this information is valuable to some external entity, and as long as the information being found or the method of finding it aligns with social good... sweet.
- EX: `What are the rates of food security in south Sudan?`
	- With enough market participants, the information will go out and get verified

# Robin Hanson's model (kinda) applied to charity
#TODO this isn't a good representation of his model. His system is way more complicated. This is loosely based on his idea.

The model is described, briefly, [here](https://forum.effectivealtruism.org/posts/ijohdoDbPvdeXMpiz/summary-and-takeaways-hanson-s-shall-we-vote-on-values-but), in the "how futarchy markets" work section

The "vote on values, bet on beliefs" model is what hanson proposed.

- First a vote sets the welfare measure. For example total number of meals distributed at a food bank. Everyone picks a "good" outcome collectively
- Then policies are proposed ("should we redirect wasted food to the food bank?")
- Then you can buy a bond based on your belief. You bet policy X will be successful, and result in more meals at the food bank, you get paid out. You can take the other side of the bet, and bet that policy X will be bad for the welfare metric (less meals at a food bank).
- The government or entity issuing the asset examines the market and implements policies that are clearly favored. If the policy isn't favored, it is not implemented, and everyone is refunded their money.


- #TODO Is it possible to align the success of the bond with the asset? For example bonds of companies who stand to benefit from that same welfare measure outcomes already. For example, electric car sales being a proxy for human development index. Or pollution reductions and costs to state for healcare. Electric car company or other company creates stock bonds conditional on policies leading to more sales being implemented.
	- Is it possible for enough money to be extracted via trading fees that it would still attract betters? 1% of 1M is only 10K. #TODO
	- #TODO what are some companies that are aligned with social good?


This can help with efficient allocation of existing capital in the case of a charity. For example, they have 10 potential projects which they may do per year. First vote on the top 5, then allow betting on which are the most likely to increase the measure of welfare compared to just doing nothing (*sometimes* a proxy for societal success) to identify the top 2. Then do them.

This might be more effective with limited resources, and it *offloads the burden of management in making a choice*. Basically, the market does the feasibility study for you. 



# Corporate "success bonds"
The idea here is a corporation pledges to donate some amount of money if they meet certain targets. They can verifiably do this with prediction markets. 

For example: "We will donate $X if we reach 100M in annual revenue"

This can be represented by a prediction market, where the corporation takes the "no" side of "will we reach 100M in revenue", and some charity takes, or is gifted, the equivalent "yes" side

Truthfully this isn't exactly a prediction market, as what we're describing would be closed to other participants and the charity would just receive those funds for free in the "yes" case. If it were a true prediction market, outside actors would be allowed in, and the charity could potentially lose money on their bet, which is no bueno.

An alternative, which needs exploration ( #TODO) is the idea of gifting prediction market shares to a charity. "In the case we do well, this money will automatically be donated to charity".


# Reading list
- [ ] [Donor Lotteries](https://forum.effectivealtruism.org/topics/donor-lotteries)
- [ ] "How manipulateable are prediction markets?" - https://arxiv.org/pdf/2503.03312	
- [ ] Not sure what this is but: https://dash.harvard.edu/entities/publication/f3660d7b-67a7-4d98-a2c1-29af8ce11b2a
- [ ] Charity prediction markets https://forum.effectivealtruism.org/posts/d43f6HCWawNSazZqb/charity-prediction-markets
- [ ] Toward impact markets: https://forum.effectivealtruism.org/posts/7kqL4G5badqjskYQs/toward-impact-markets-1
- [ ] Impact markets may incentivize predictable net-negative projects: https://forum.effectivealtruism.org/posts/74rz7b8fztCsKotL6/impact-markets-may-incentivize-predictably-net-negative
- [ ] How one bond introduced a new way to mobilize private capital: https://www.worldbank.org/en/news/feature/2026/04/01/five-years-on-how-one-bond-introduced-a-new-way-to-mobilize-private-capital
- [ ] ["**Resolving the Filecoin RetroPGF Round 2 Prediction Markets: Lessons Learned**" google doc](https://docs.google.com/document/d/1rF-yAxWspDQLqPlOWVlra6d2POhr3EBlJR6I5o90sAY/edit?tab=t.0) 

# Thinking paths
- [ ] List all of the described attributes of all prediction markets i can think of and locate commonalities and ideate. 
- [ ] try to combine two properties into a real world idea. Then try to add another property in, in a synergistic way. add another and another. 