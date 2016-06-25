
this document gives you a line by line description of what's required to setup and run an election using code.vote and belenios underlying cryptographic protocol

# Root's Guide

Please ask us to create a server instance for you

# Administrator's guide

0. login to your code.vote server with your userid and password

        $ SSH AdminUserID@code.vote
        AdminUserID@code.vote's password:
    
### setting up the election 

1. Generate an UUID with the `uuidgen` command.

        $ uuidgen
         4f112241-8b3c-4b6b-8995-9c224c44867d
    

2. Edit `questions.json`

3. create the **bulletin board**

      `belenios-tool mkelection --uuid $UUID --group default.json --template questions.json`

to generate `election.json`

the fingerprint of the election is 

4. send `$UUID` to the [**census**](https://github.com/NicleDouarec/code.vote/wiki/Census-Guide)
5. Check the published `election.json`,`public_keys.jsons`, `public_creds.txt` and create an empty`ballots.jsons`files

### Tallying the election

 1. check  `election.json`,`public_keys.jsons`, `public_creds.txt` and `ballots.jsons`files
 2. Concatenate the `XXXXX_decryption.json` published by each trustee into a `partial_decryptions.jsons`, in the same order as in
    `public_keys.jsons`.
 3. Run `belenios-tool finalize`.  It will create
    `result.json`. 
Publish this file on the **bulletin board**, along with the files listed in the first step above. The whole set will enable universal
    verifiability.

Note: `partial_decryptions.jsons` is a temporary file whose contents is embedded in `result.json`, so it can be discarded.

