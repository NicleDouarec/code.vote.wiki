Welcome to the code.vote wiki!

this document gives you a line by line description of what's required to setup and run an election using code.vote and belenios underlying cryptographic protocol


## bulletin board

there is no human user associated with the bulletin board which simply records all the files guaranteeing the integrity of the voting system, and beyond, the election. The algorithm is as follows :

For each received ballot, append it to `ballots.jsons` and run:

    belenios-tool verify 

If no error is reported, publish the new `ballots.jsons`; otherwise,
the new ballot is incorrect and revert `ballots.jsons` to its
previous state.

Note that each ballot must be authenticated in order to prevent the **census** from stuffing the ballot box.

_____________________

## Auditor' Guide

**ANYONE** can be an auditor. Everyone who aims to play a role
in an election should start by auditing the election data.

During an election, anybody has read only access to the following files:

 * `election.json`: election parameters
 * `public_keys.jsons`: trustees' public keys
 * `public_creds.txt`: the public keys associated to valid credentials
 * `ballots.jsons`: accepted ballots

Note that the last one is dynamic, and evolve during the election. At
the end of the election, it is frozen and a `result.json` file will be
published.

simply run the following command

    belenios-tool verify


