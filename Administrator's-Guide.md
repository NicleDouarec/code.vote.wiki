
login to your code.vote server with your userid and password

        $ SSH AdminUserID@code.vote
        AdminUserID@code.vote's password:
    
### setting up the election 

1. Edit `template.json`and `metadata.json, for example :

        nano $DIR/template.json
        nano $DIR/metadata.json

2. create the **bulletin board**

      `belenios-tool mkelection --uuid $UUID --group $GROUP --dir $DIR --template $DIR/template.json`

to generate `election.json`.

The election fingerprint, displayed on the [**bulletin board**](https://github.com/NicleDouarec/code.vote/wiki/Bulletin-Board), is the compact Base64 encoding of the SHA256 of 'election.json'. It can be computed from a POSIX shell by piping it into:

      sha256sum | xxd -r -p | base64


3. Check the published `election.json`,`public_keys.jsons`, `public_creds.txt` and create an empty`ballots.jsons`files

### Tallying the election

 1. check  `election.json`,`public_keys.jsons`, `public_creds.txt` and `ballots.jsons`files
 2. Concatenate the `XXXXX_decryption.json` published by each trustee into a `partial_decryptions.jsons`, in the same order as in
    `public_keys.jsons`.
 3. Run `belenios-tool finalize`.  It will create `result.json`. 
 4. Publish `result.json` on the [**bulletin board**](https://github.com/NicleDouarec/code.vote/wiki/Bulletin-Board), along with the files listed in the first step above. The whole set will enable universal verifiability.

Note: `partial_decryptions.jsons` is a temporary file whose contents is embedded in `result.json`, so it can be discarded.

