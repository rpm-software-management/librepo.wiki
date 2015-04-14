
    export GNUPGHOME="./tmpkeyringdir"

    # Import a key and verify a file by detached signature
    gpg --import repomd.xml.key
    gpg --verify repomd.xml.asc repomd.xml

    # Gen a gpg key
    gpg --gen-key
    gpg --armor --export <you@yourisp.net> > mykey.asc

    # Sign a file (detached signature)
    gpg --output repomd.xml.asc --detach-sig repomd.xml