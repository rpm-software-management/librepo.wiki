
    export GNUPGHOME="./tmpkeyringdir"

    gpg --import repomd.xml.key
    gpg --verify repomd.xml.asc repomd.xml

    gpg --gen-key
    gpg --armor --export <you@yourisp.net> > mykey.asc

    gpg --output repomd.xml.asc --detach-sig repomd.xml