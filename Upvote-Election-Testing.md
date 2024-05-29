# Upvote Election Testing

Testing is complex but can be simplified the using the upvotescript.js script. 

It's not an out of the box solution - many times, one will have to manually modify the upvote script

## Installation 

Use the repo root directory for all things scripts. 

In the root directory:
`npm install`

## Create A DAO

Available networks are: 
- eosMainnet
- eosTestnet
- telosMainnet
- telosTestnet

```
EOSIO_NETWORK=eosMainnet ./scripts/upvotescript.js create_dao upvotetest2 "Upvote Test 2" illum1nation
```

=> execute the ESR or sign the QR code

## Add members

This onboards 50 specific accounts - use your own accounts here (modify the script)

```
EOSIO_NETWORK=eosMainnet ./scripts/upvotescript.js onboard_accounts illum1nation upvotetest2
```
