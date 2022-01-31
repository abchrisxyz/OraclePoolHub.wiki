Kind of a sitemap showing what's goes where and what is needed.
This is not a description of the MVP, more of a placeholder for ideas, thoughts and longer term objectives.

# Landing page
I want to:
- Learn more --> links to Docs
- Inspect pools & oracles --> links to Pool Explorer & Oracle Explorer
- Run an oracle --> links to Registration
- Create a pool --> links to Launcher
- Fund a pool --> links to Funding

# Sections/Components

## Docs
A section providing easy to understand explanations of oracle pools and related concepts.

## Pool explorer
Purpose: Find all there is to know about a pool.

Things to show:

- Basic info:
  - Launch data (launch date and summary of pool creation settings - see Launch bellow)
  - Total funding and spending to date
  - Number of datapoints posted

- Active oracles over time vs consensus number (minimal number of oracles within deviation threshold)

- Distributed vs total number of minted oracle tokens: If a large fraction of oracle tokens are still not distributed, a pool owner could potentially use them to influence the pool at an appropriate time. Of course all tokens could be distributed to addresses actually controlled by a single entity, that's where pool and oracle monitoring comes in.

- Pool deviation: If the data source for a given pool is know (e.g. ERG/USD feed from Coingecko), which would be the case for pools launched from the hub, the pool prediction can be compared to the actual data feed. Synchronised oracle deviations could therefore be picked up and flagged.

- Pool usage, e.g. number of dapps or number of transactions relying on  a given pool's data. (Is this trackable from txs? Check sigmausd transactions for presence of ERG/USD data-inputs).

## Oracle explorer
List of operating and aspiring oracle operators.

For each oracle, shows:

- Address verification status (see Registration)
- Social handle (Discord, telegram) available (would become visible for pool owners only at or after oracle enrolment)
- Email available (would become visible for pool owners only at or after oracle enrolment)
- Pools enrolled with
- Reliability (from past performance; pool specific)
 - % epochs with datapoint submission
 - % accepted/rejected datapoints
 - % of collections

## Registration
Enroll aspiring oracle operators.

Need to collect:

- Address, with verified ownership through:
  - sending small amount to project address
  - Nautilus wallet message signing ?
- Optional verification levels
  - Social media handle (Discord/Telegram/Twitter)
  - Email (can imagine some pool owner would like to the possibility of reaching to oracle operators)
  - Urbit [Visor](https://github.com/dcSpark/urbit-visor)?

## Launcher
Guided workflow to launch a pool.

Steps/forms:

- Pool description and meta data
  - Name/Description (pools don't have unique identifiers - other than their contract addresses - so need to associate some description)

- Pool Configuration
  - Source (e.g. coingecko ticker/url/api)
  - Number of oracles
  - Consensus number
  - Deviation parameter
  - Epoch preparation duration (in number of blocks)
  - Live epoch length (in number of blocks)
  - (Staked amount - not supported by oracle core yet)

- Generate custom oracle connector and make available for download

- Oracle selection
  - Random (from list of operators satisfying criteria, e.g. has verified address)
  - Handpick from register

- Collect funds (amount TBD) for initial pool funding and to cover pool creation transactions. This also helps prevent the creation of useless pools.

- Launch (this is where we interact with the chain)
  - Mint pool and oracle tokens (CHECK: does this need to be signed by pool creator, or could it be done by hub owned wallet?)
  - Distribute oracle tokens to selected operators

## Funding
Display current pool funding and provide instructions (i.e. where to send ERG to).
Not sure if necessary as funding is pretty straight forward. Might be good to highlight the fact pools need funding to operate.
