
    export GNUPGHOME="./tmpkeyringdir"
    gpg --import repomd.xml.key
    gpg --verify repomd.xml.asc repomd.xml