# Transforms, Pipelines, Cached States

While developing Democracy, it became clear that interacting with smart
contracts was a primary operation. However, for most contracts, especially
those using zero-knowledge proofs like AZTEC, the inputs to smart contract
methods themselves are the results of quite length computation, combining
multiple pieces of state in possibly different locations on the network.
These include:

* Contract ABIs
* Contract deployed addresses, especially for multiple deploys of a (e.g.) security token
* Compiled EVM bytecode to deploy
* Constructor arguments to deployed contracts
* AZTEC notes (including private/public keys to hydrate/rehydrate them)
* AZTEC join-split proofs
* EIP712 signatures linking any of the above together for security trading

Many of the operations to produce these are computationally intensive and
can take up to a minute of running time, chiefly:

* Loading the Solidity `npm` module and compiling Solidity code into EVM bytecode
* (Confidentially) minting new AZTEC notes
* Creating and validating AZTEC join-split operations

Writing code to do all of these operations could potentially involve a lost of
copy-pasted code that is error-prone and unmaintainable.

To solve these problems in a unified and reusable way, we identified three key concepts:
transforms, pipelines, and cached states.

### Transforms

A basic operation (such as minting or confidentially transferring above) can be grouped into
an asynchronous Javascript function called `transform`, so-called because it *transforms*
input state (as an Immutable Map) into an output state (also an Immutable Map).

For example, one common transform is computing an AZTEC public key from a Democracy account:

```
const secp256k1 = require('@aztec/secp256k1')
const { wallet } = require('demo-keys')

const publicKeyTransform = async (address: EthereumAddress) => {
    const account = wallet.getAccountSync(address)
    const publicKey = secp256k1.generateFromPrivate(account.get('privatePrefixed'))
    const aztecPublicKey = `0x04` + publicKey.slice(2)
    return Map({
      publicKey: aztecPublicKey
    })
}
```

The chief benefit of this so far is that the (deeply) Immutable Maps prevent accidental
changes in the inputs, in case they are shared elsewhere.

These functions can be arbitrarily complex and flexible, but by themselves, they hardly seem
much improvement over just bare Javascript functions. We continue.

### Pipelines

Transforms are limited in their scope / length, not just for readability, but for re-usability.
For example, the above `publicKeyTransform` is usually used in a confidential transfer
operation, which itself repeated twice, once for
the maker of a trade and a second time for the taker. To parameterize the public key mixin


```
const mPublicKeyBuyer = 
const secp256k1 = require('@aztec/secp256k1')
const { wallet } = require('demo-keys')

const publicKeyTransform = async (address: EthereumAddress) => {
    const account = wallet.getAccountSync(address)
    const publicKey = secp256k1.generateFromPrivate(account.get('privatePrefixed'))
    const aztecPublicKey = `0x04` + publicKey.slice(2)
    return Map({
      publicKey: aztecPublicKey
    })
}
```
