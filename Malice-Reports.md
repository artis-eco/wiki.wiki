# General Malice Reports
## Known by all Validators Contributing to a Block

Can be reported via a system call - implicit 2/3 majority report.

* Validators who did not make it into the contribution set

## Known only by individual validators

Has to be reported by validators individually, threshold to be defined (1/3 or higher).

* Could not connect to validator
* Received malformed messages from validator
* Random number repeats
* Empty transaction set

# Malice Report before Pending Validator Set Commit

## Known by all Validators

Data in on-chain for everybody to see.

* Potential pending validator failed to commit parts/acks to the KeygenHistory contract
* Potential pending validator wrote garbage to the KeyGenHistory contract

## Known only by individual validators

Has to be reported by validators individually, threshold to be defined (1/3 or higher).

* Cannot directly connect to potential pending validator
