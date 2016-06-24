Welcome to the code.vote wiki!

this document gives you a line by line description of what's required to setup and run an election using code.vote and belenios underlying cryptographic protocol


## How does the bulletin board work ?

there is no human user associated with the bulletin board which simply records all the files guaranteeing the integrity of the voting system, and beyond, the election. The algorithm is as follows :

For each received ballot, append it to `ballots.jsons` and run:

    belenios-tool verify 

If no error is reported, publish the new `ballots.jsons`; otherwise,
the new ballot is incorrect and revert `ballots.jsons` to its
previous state.

Note that each ballot must be authenticated in order to prevent the **census** from stuffing the ballot box.
