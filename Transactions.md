# Transactions in Gunero

## Overview

A Gunero transaction enables two parties, one sender and one receiver, to agree to a trade of a token
from the sender to the receiver. A valid transaction must show the following:
1. The sender has custody of the token
2. The sender has the ability to conduct a transaction
3. The receiver has the ability to receive custody of that token.

We also wish to maintain these properties to a transaction:
1. The sender and receiver do not reveal who they are to any party, outside of themselves
2. The token is not traceable to either the sender or the receiver before, during, or after the transaction.
3. The transaction achieves finality (non-revokeability) once confirmed.

We have designed custom zk-SNARK circuits to enable the transaction to meet these goals.
Read more about them [here]() and [here]()

## Transaction structure

| Name | Data-size (bytes) | Description |
| --- | --- |:--- |
| Transaction Version | W | Version of the transaction's layout. Used to determine consensus rule version |
| Token ID | 32 | The `sha256` hash of the firearm's serial number and the tokenization `nonce` |
| Inclusion Proof Merkle Root | 32 | The root of the tree used to validate sender and receiver's inclusion in the public list. NOTE: Both sender and receiver use same root hash |
| Sender Status | 1 | The current status of the sender in the public list |
| Sender Inclusion Witness | X | The witness data to show that the sender is able to perform a transaction |
| Receiver Status | 1 | The current status of the receiver in the public list |
| Receiver Inclusion Witness | X | The witness data to show that the receiver is able to perform a transaction |
| Token Spend Witness | Y | The witness generated from the proof of ability to spend the token |
| Receiver Proving key | Z | The proving necessary to show the receiver can spend the token in the next transaction. NOTE: Replaces previous proving key for token upon confirmation |

## Caveats

There are some caveats to a Gunero transaction:
1. There are no fees charged. Hence where there is no space for them
2. There is no ability to join or split tokens. That option is not included.
3. A transaction is not considered final until it has been included in a block.
At that point, the database will reflect an update of the Token ID to the new Proving Key