# Fenc

> **Educational experiment — not production cryptography.** Fenc uses the obsolete RC4 stream cipher and stores an unkeyed SHA-256 digest of the plaintext. That digest is not a keyed authentication mechanism: someone who can modify the encrypted file can also replace the digest. A successful round trip or digest comparison does not establish confidentiality, authenticity, or tamper resistance.

Fenc is a small C exercise that encrypts and decrypts files with an RC4-based stream cipher, then compares a stored plaintext SHA-256 digest after decryption. It preserves the original learning-oriented format; it is not a modern authenticated-encryption design.

The project contains two programs:

- `fe` — file encryptor
- `fd` — file decryptor

## File format

Encrypted files are written in the following format:

```text
[ 2-byte padsize source ][ random padding ][ 32-byte SHA-256 hash ][ ciphertext ]
```

Where:
- the first 2 bytes are random bytes used to derive the padding size
- the padding size is computed as padsize % 4096
- the padding is random junk data placed before the encrypted payload
- the SHA-256 hash is computed from the original plaintext
- the ciphertext is the RC4-encrypted file content

## Features

- Encrypts arbitrary files for a local exercise
- Decrypts encrypted files
- Compares an unkeyed SHA-256 digest after decryption
- Uses a temporary output file during decryption
- Rejects data when the recomputed digest does not match

## Project structure

```text
.
├── fe.c         # file encryptor
├── fd.c         # file decryptor
├── fe.h         # encryptor header
├── fd.h         # decryptor header
├── rc4.c        # RC4 implementation
├── rc4.h        # RC4 header
├── sha256.c     # SHA-256 implementation
├── sha256.h     # SHA-256 header
├── makefile     # build rules
└── test.sh      # basic test script
```

## Usage
### Encrypt a file
```
./fe <input_file> <encrypted_file>
```

Example:
```
./fe hello.txt hello.enc
```

The program will prompt for a key.

### Decrypt a file
```
./fd <encrypted_file> <output_file>
```
Example:

```
./fd hello.enc hello.dec
```

The program will prompt for the same key used during encryption.

If the key is wrong or the encrypted file has been modified, the digest comparison will usually fail and the output file will not be kept. This is not authenticated tamper detection.

## Testing

A simple test script is included.

Run:
```
./test.sh
``` 

The script will:

1. create a plaintext test file
2. build the project
3. encrypt the test file
4. decrypt the encrypted file
5. compare the decrypted file with the original

If everything works correctly, the script should report that the decrypted file matches the original.

## Digest comparison (not authentication)

During encryption:

- the plaintext is hashed with SHA-256
- the resulting 32-byte **unkeyed** digest is written into the encrypted file header
- the plaintext is then encrypted and written as ciphertext

During decryption:

- the stored hash is read from the encrypted file
- the ciphertext is decrypted into plaintext
- the plaintext is hashed again
- the computed hash is compared with the stored hash

If the hashes do not match, the decryptor reports a digest mismatch and removes the temporary output file. Because the digest is not keyed, anyone who can rewrite the file can recompute it; this check is useful for demonstrating the format and detecting accidental damage, not for authenticating data.

## Notes

- RC4 is used here for learning purposes and is not recommended for modern secure systems.

- For real-world applications, use a reviewed authenticated-encryption construction instead, such as AES-GCM or ChaCha20-Poly1305, with proper key management and password derivation.

## Example workflow

```
echo "Hello World!" > hello.txt
./fe hello.txt hello.enc
./fd hello.enc hello.dec
cmp hello.txt hello.dec
```

If the files match, this exercise's encrypt/decrypt round trip is working; it is not evidence that the construction is secure.

## Exit behavior
### Encryptor
- writes the encrypted file on success
- returns an error if file operations fail

### Decryptor
- writes decrypted output to a temporary file first
- compares the stored, unkeyed SHA-256 digest before renaming the temp file
- deletes the temporary file if verification fails

## Future improvements
Possible improvements for the project:
- replace RC4 with a modern cipher
- derive keys using a password-based key derivation function
- store metadata more explicitly in the header
- add automated tests for wrong keys and tampered files
- refactor shared helper functions into a common utility module
