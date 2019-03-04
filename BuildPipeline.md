The Build Pipeline
==================

Build management is one of the chief things you expect from an Ethereum framework,
to automate common tasks of managing dependencies between many contracts,
generating needed artifacts, and getting on with the more interesting parts of
building a community protocol.

The following pipeline describes the process of turning contract code written in a
high-level language, like Solidity, into something that can be run on an Ethereum
Virtual Machine. Each stage produces (file) artifacts as outputs that are then fed
as inputs into the succeeding stage.

* *Compiling* high-level inputs (`Contract.sol`) into EVM bytecode with placeholders for
  libraries and an Application Binary Interface (ABI) for later contract interaction.
* *Linking* compiled outputs, with previous deploys to replace the library placeholders,
  along with a spending account for paying the gas costs of deploying.
* *Deploying* linked outputs to a blockchain as running EVM bytecode. This is where
  ETH is first spent.
* *Operating* on deployed contracts by sending mutator methods (requiring ETH expenditures)
  and receiving data from read-only methods

## Compiling

Compiling takes in a starting parent directory to search for a specific source file (the optional second argument)
```
async () => {
    await demo.compile('contracts', 'TestLibrary.sol')
}
```
Democracy currently writes all compile outputs into a single flat directory structure called `compiles`.
It can be safely ignored in `git` commits and can be safely deleted to force re-compilation.

## Linking

Linking takes a previously compiled contract, replaces any placeholders left
for libraries that it uses, and links it with a spending account,
which will later pay the fees, and a network where it will be deployed.

The word `linking` here refers both to the traditional sense of linking object code
in separate files into a single binary file, and also linking needed information
together to reduce the amount of arguments needed in later stages.

```
async () => {
    linkLib = await demo.link('TestLibrary', 'test', 'account0', 'link')
}
```

## Deploying

Deploying code, or uploading it, to a blockchain transforms it from lifeless
opcodes on your hard drive to something that can interact with people and
other robots all over the internet.

It takes a previously linked contract from the previous stage and instantiates
a new contract on the given blockchain from the given spending account, passing
in as

## Operating

## Departures

Because compiling, linking, deploying, and operating are just Javascript function calls,
arbitrarily complex combinations of contracts and their build pipelines can be combined
into a single file, which we call a `departure`.

Departures typically have two methods, both asynchronous.
A `depart` method which coordinates the compiling, linking,
and deploying of contracts to a blockchain, as well as any initializing operations on the
blockchain. A `clean` method cleans up the
generated artifacts so that the same departure can be used again in the future with
clean results.

Here's an example of a departure, which can be found in the file [departures/multilib.js]()
in the repo.

```
const demo   = require('..')
const { Map, List }
             = require('immutable')
const assert = require('chai').assert

let compiles = List([])
let links    = List([])
let deploys  = List([])

// Globals shared by depart and clean
const eth = demo.getNetwork('test')

const depart = async () => {

  const networkId = await eth.net_version()

  compiles = compiles.push('TestLibrary')
  if (!demo.getContract('TestLibrary')) {
    await demo.compile('contracts', 'TestLibrary.sol')
  }

  compiles = compiles.push('TestLibrary2')
  if (!demo.getContract('TestLibrary2')) {
    await demo.compile('contracts', 'TestLibrary2.sol')
  }

  compiles = compiles.push('TestUseLibrary2')
  if (!demo.getContract('TestUseLibrary2')) {
    await demo.compile('contracts', 'TestUseLibrary2.sol')
  }

  let linkLib = demo.getLink(networkId, 'TestLibrary-link')
  if (!linkLib) {
    linkLib = await demo.link('TestLibrary', 'test', 'account0', 'link')
  }
  assert(demo.isLink(linkLib), `Object ${linkLib.toString()} is not a link.`)
  links = links.push('TestLibrary-link')

  let linkLib2 = demo.getLink(networkId, 'TestLibrary2-link')
  if (!linkLib2) {
    linkLib2 = await demo.link('TestLibrary2', 'test', 'account0', 'link')
  }
  assert(demo.isLink(linkLib2))
  links = links.push('TestLibrary2-link')

  let deployLib = demo.getDeploy(networkId, 'TestLibrary-deploy')
  if (!deployLib) {
    deployLib = await demo.deploy('TestLibrary', 'test', 'link', 'deploy')
  }
```