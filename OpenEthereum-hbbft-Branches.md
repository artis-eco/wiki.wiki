The hbbft consensus engine requires a number of features to be added to the OpenEthereum code base. If deliverable independent from the hbbft engine implementation itself those changes are maintained in separate branches and re-based with the current master branch for contribution to the main OpenEthereum repository.

## [df-hbbft-engine](https://github.com/artis-eco/openethereum/tree/df-hbbft-engine)

Main integration branch for the OpenEthereum hbbft consensus engine.

## [df-engine-get-transactions](https://github.com/artis-eco/openethereum/tree/df-engine-get-transactions)

Branch implementing the ability to query the transaction queue from consensus engines.

## [df-create-block-at](https://github.com/artis-eco/openethereum/tree/df-create-block-at)

Branch to create a new (unsealed) block at a specific block # and with a specific set of transactions

## [df-targeted-consensus-messages](https://github.com/artis-eco/openethereum/tree/df-targeted-consensus-messages)

Branch to add the feature to send and receive consensus messages to/from specific peers (usually other consensus validator nodes).

## [df-on-transactions-imported](https://github.com/artis-eco/openethereum/tree/df-on-transactions-imported)

Notifies engines when new transactions have been imported.

## [df-transaction-hash-trait](https://github.com/artis-eco/openethereum/tree/df-transaction-hash-trait)

Implements the `Hash` trait for UnverifiedTransaction