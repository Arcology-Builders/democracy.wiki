# Live Directory

We use Whisper, Ethereum's sibling distributed messaging protocol, to populate a live real-time-updatable directory of which users have visited the Democracy.js static site (in the future, could be any static site, like that of a decentralized exchange).

We outline the design and implementation of such a system here.

## Desiderata

Such a protocol would

* Allow users to identify themselves pseudonymously with a unique identifier
* Allow users to post messages to a configurable public channel, with a well-known published key 
* Allow users to post messages readable only to a particular user (private)
* Allow users to specify that certain messages persist for a maximum time-to-live

Use Cases:

* A user wishes to make their pseudonym and other dapp-specific information (aka recipient public keys) available starting now until a particular time in the future, for receiving data (assets or information) from other users or to notify others of their last online time.
* A user wishes to advertise a trade (offer to sell) publicly, but accept offers privately
* A user wishes to make an offer to buy privately, after seeing a public offer

## Democracy.js Recipient Use Case

A Democracy.js user wishing to receive ZK funds via AZTEC protocol will need to post the following data

* Whisper ID
* Last online time
* Whisper 

