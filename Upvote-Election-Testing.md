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

```
EOSIO_NETWORK=eosMainnet ./scripts/upvotescript.js  create_upvote_election <daoName> <ownerAccountName> <minutes>
```

Example
```
EOSIO_NETWORK=eosMainnet ./scripts/upvotescript.js  create_upvote_election upvotetest2 illum1nation 30
```

Now we can see in the user interface that an election is about to start, and members can also start to sign up

Clicking "election" tab shows this

<img width="1098" alt="image" src="https://github.com/hypha-dao/hypha-smart-contracts/assets/65412/a6910f46-93e3-4433-abf1-7ea5931b6185">


## Add delegate badges

All members who want to participate in the UpVote election must apply for delegate badges. 

This is instant in the user interface, these special badges are always auto approved, so no one has to wait or vote. 

Through the script it's batched for the accounts added before.

```
EOSIO_NETWORK=eosMainnet ./scripts/upvotescript.js  delegate_badge upvotetest2 50
```

_Note: According to upvote election rules delegate badges can only be applied for in the 24 hours before an upvote election_

## Set random seed (BTC block header)

```
EOSIO_NETWORK=eosMainnet ./scripts/upvotescript.js  seed <daoId>
```

Example:
```
EOSIO_NETWORK=eosMainnet ./scripts/upvotescript.js  seed 1650
```



## Start the election
Or wait for it to start based on time

## Vote

```
EOSIO_NETWORK=eosMainnet ./scripts/upvotescript.js vote upvotetest2
```
This votes with all 50 bots

## Future development

To build out and use these scripts in production or for more formalized testing, the code should be changed to always produce ESR codes to sign - this way private keys don't need to go into the .env file. 
Also, many of these commands have many actions in sequence - these should be batched, maybe 10 at a time, and signed by ESR or QR code

As it is, many of the commands have to be manually re-run because the endpoints on EOS throttle requests or time out for other reasons. So it usually is the case that the commands for 50 actions can't be successfully run at one time. 
Batching actions and using ESR signing through anchor wallet would solve that issue. 