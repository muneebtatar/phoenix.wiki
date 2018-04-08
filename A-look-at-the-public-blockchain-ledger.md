The main objective of any node on the Phoenix network will be to manage the public ledger of lottery participants. This public ledger is based on the <a href="https://en.wikipedia.org/wiki/Blockchain">blockchain model</a> introduced by Bitcoin.

Each block in the ledger can be treated as an anonymous participant or as a bitcoin address of an anonymous lottery participant. This address is then used to sent the winnings to if the block wins. A block is basically a JSON object and hence the blockchain uses the open-standard <a href="https://www.json.org/">JSON</a> data interchange file format.

<h2>The block structure</h2>

As a JSON object, the block consists of <a href="https://en.wikipedia.org/wiki/Attribute%E2%80%93value_pair">key-value pairs</a> (KVPs).

* <code>blockHash</code>: A SHA-256 hash generated using all of the keys present in the block, including <code>previousBlockHash</code>.
* <code>previousBlockHash</code>: The cryptographic hash of the previous block.
* <code>blockPosition</code>: The numerical position of the block from the genesis block - which has a <code>blockPosition</code> of <code>0</code>.
* <code>roundId</code>: The ID of the round to which the block belongs to.
* <code>timestamp</code>: A Unix timestamp at which the block was created.
* <code>BTCAddress</code>: The bitcoin address to which the winnings will be sent if the block wins.
* <code>verificationTXID</code>: A bitcoin transaction ID which will be used in the verification process to check whether the user has paid the fee to join the round.

<h2>The round</h2>

The Phoenix lottery consists of rounds. Each round has a goal of a specific BTC amount that has to be raised. After the amount is raised, a winner is decided upon between the nodes present in the network and the winnings are transferred to the bitcoin address of the winning block. The round is closed and a new round starts.

Each round has its own blockchain ledger.
