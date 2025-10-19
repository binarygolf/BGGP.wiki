Keeping some stuff here that may be useful

Refer to the [full verifier guide](https://github.com/binarygolf/BGGP/wiki/BGGP-Verifier-Guide) for more info! 

## Table template for new file types

```
| Size | Author | Type | BGGP | Score | Issue | Writeup | Note |
|------|--------|------|------|-------|-------|---------|------|
```

## Palindrome Validator for BGGP1

This script will reverse a file and display the hashes to verify that it is a palindrome:

```sh
#!/bin/bash

if [ "$#" -lt 1 ]; then
  echo "Usage: $0 <filename>"
  exit 1
fi

perl -0777pe '$_=reverse $_'  $1 > $1.R
sha256sum $1
sha256sum $1.R
```
