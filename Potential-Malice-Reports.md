# General Malice Reports
## Known by all Validators Contributing to a Block

Can be reported via a system call - implicit 2/3 majority report.
All contributing validators have all contributions in the same order and form.

This allows them to determine:
* Validators who did not make it into the contribution set
* Validator sent malformed transactions
* Validator sent repeating random number
* Validator sent no transactions

## Known only by individual validators

Has to be reported by validators individually, threshold to be defined (1/3 or higher).

* Could not directly connect to potential pending validator
* Validator sent malformed transactions
* Validator sent repeating random number
* Validator sent no transactions

# Malice Report before Pending Validator Set Commit

## Known by all Validators

Data in on-chain for everybody to see.

* Potential pending validator failed to commit parts/acks to the KeygenHistory contract
* Potential pending validator wrote garbage to the KeyGenHistory contract

## Known only by individual validators

Has to be reported by validators individually, threshold to be defined (1/3 or higher).

* Could not directly connect to potential pending validator
