# Introduction
This page provides commentary on how developers can sign CC release artifacts as well as how consumers of CC can have confidence in checking artifact signatures which accompany releases.

# Developers
Each CC release manager should add their public PGP key to the CC [KEYS](https://github.com/crawler-commons/crawler-commons/blob/master/KEYS) file. This file contains the PGP keys of various developers. Please don't use them for email unless you have to. Their main purpose is code signing.

Examples of importing this file in your keystore:
```
gpg --import KEYS.txt
```

Examples of adding your key to this file:
```
pgp -kxa <your name> and append it to this file.
  (pgpk -ll <your name> && pgpk -xa <your name>) >> this file.
  (gpg --list-sigs <your name && gpg --armor --export <your name>) >> this file.
```
# Verifing Releases -- for Consumers
It is essential that you verify the integrity of the downloaded files using the PGP, MD5 and/or SHA signatures published with every CC release.

[Verifying Apache HTTP Server Releases](http://httpd.apache.org/dev/verification.html) is an excellent document explaining more information on why you should verify software releases.

We strongly recommend you verify your downloads with at least both PGP and MD5. Guidance for doing so is provided below.

## PGP Signature
The PGP signatures can be verified using PGP or GPG. First download the [KEYS](https://github.com/crawler-commons/crawler-commons/blob/master/KEYS) as well as the asc signature file for the relevant distribution.
```
$ gpg --import KEYS
$ gpg --verify apache-gora-X.Y.Z-src.tar.gz.asc
```

## MD5 Signature

Alternatively, you can verify the MD5 signature on the files. A unix program called md5 or md5sum is included in many unix distributions.
```
$ md5sum apache-gora-X.Y.Z-src.tar.gz
```
or if you are on Mac OSX you can do
```
$ md5 apache-gora-X.Y.Z-src.tar.gz
```
