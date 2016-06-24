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


