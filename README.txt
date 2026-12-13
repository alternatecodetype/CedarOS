CedarOS v0.4 ISO assembly (Linux)

1. Download all four CedarOS-v0.4.iso.part files from the release.
2. Extract this ZIP into the same folder as the four parts.
3. Open a terminal in that folder and run:

   sh assemble-cedaros.sh

The script joins the parts, checks the SHA-256 checksum, and creates
CedarOS-v0.4-final-amd64.iso. You need about 7.6 GB of additional free space.
It will not overwrite an existing ISO with that name.

SHA-256:
3d909fc8fd920ddf6871559b15d302e21cdc8c36b672151f47a142941c3a9dfe
