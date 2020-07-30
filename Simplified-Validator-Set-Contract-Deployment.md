To test/develop epoch changes without the full complexity of POSDAO contracts we use a simplified contract supplying exactly what the hbbft Engine needs, and not more.

# Current functions in use by the hbbft Engine

## ValidatorSet Contract

At address 1000000000000000000000000000000000000001:
* staking_by_mining_address
  * Returns the *address* of the staking address corresponding to a mining address.
* get_validators
  * Returns *addresses* of validators

## Staking Contract

At address 1100000000000000000000000000000000000001:
* get_pool_public_key
  * Returns the public key of the *mining* Address corresponding to the given staking(pool) address.

## KeygenHistory Contract

At address 8000000000000000000000000000000000000000:
* parts
  * Returns the part belonging to a mining address.
* get_acks_length
  * Returns the number of ack messages for the given address.
* acks
  * Returns the nth ack for the given address.

# Functions to use for a simplified ValidatorSet Contract

## ValidatorSet Contract

At address 1000000000000000000000000000000000000001:
* get_validators
  * Returns *addresses* of validators
* get_public_key
  * Returns the public key for the given address

## KeygenHistory Contract

At address 8000000000000000000000000000000000000000:
* parts
  * Returns the part belonging to a mining address.
* get_acks_length
  * Returns the number of ack messages for the given address.
* acks
  * Returns the nth ack for the given address.