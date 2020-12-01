# GPG (GNU Privacy Guard)

## Verify signature
`gpg --verify signature.sig file`

## import public key
`gpg --keyserver '<key server>' --recv-keys <fingerprint>`

Note, the key server is represented as a string.

For key servers, see `https://sks-keyservers.net/`, for example, `hkp://pool.sks-keyservers.net:80`.

# error
`WARNING: This key is not certified with a trusted signature! There is no indication that the signature belongs to the owner.`

No public key that you have trusted has signed the key in question.