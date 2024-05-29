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

## Create an election

## Add delegate badges

All members who want to participate in the UpVote election must apply for delegate badges. 

This is instant in the user interface, these special badges are always auto approved, so no one has to wait or vote. 

Through the script it's batched for the accounts added before.

```
EOSIO_NETWORK=eosMainnet ./scripts/upvotescript.js  delegate_badge upvotetest2 50
```

_Note: According to upvote election rules delegate badges can only be applied for in the 24 hours before an upvote election_


## Start the election
Or wait for it to start based on time

## 