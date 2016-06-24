Trustee's guide

login to your code.vote server with your userid and password

$ SSH TrusteeID@code.vote
TrusteeID@code.vote's password:
create your trustee keys

Generate a trustee keypair with the command line :

belenios-tool trustee-keygen

It will generate two files, XXXXXXXX.public and XXXXXXXX.private, containing respectively the public and the private key.

keep the private key with extreme care
publish the public key file to THE bulletin board.
When the election is open, you must check that your public key is present in the published public_keys.jsons.
Decrypt the results

To compute your decryption share, run:

belenios-tool decrypt --privkey /path/to/privkey > XXXXXXXX_decryption.json
Publish XXXXXXXX_decryption.json to the bulletin board.

Note: be sure to authenticate all your input files when you use your private key!