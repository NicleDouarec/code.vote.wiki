Login to your code.vote server with your userid and password

        $ SSH TrusteeID@code.vote
        TrusteeID@code.vote's password:

### create your trustee keys

1. Generate a trustee keypair with the command line 

        belenios-tool trustee-keygen --group $GROUP

It will generate two files, `XXXXXXXX.pubkey` and `XXXXXXXX.privkey`, containing respectively the public and the private key.

2. keep `XXXXXXXX.privkey` with extreme care 
3. post `XXXXXXXX.pubkey` on the [**bulletin board**](https://github.com/NicleDouarec/code.vote/wiki/Bulletin-Board)


         cat *.pubkey >> $DIR/public_keys.jsons

4. erase the files on the server with command


         rm -f *


When the election is open, you must check that your public key is present in the published `public_keys.jsons`of the **bulletin board**.

### Decrypt the results

To compute your decryption share, run:

    belenios-tool decrypt --privkey /path/to/privkey > XXXXXXXX_decryption.json

Publish `XXXXXXXX_decryption.json` to the **bulletin board**.

Note: be sure to authenticate all your input files when you use your private key!
