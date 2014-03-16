Remove the passphrase protection from the private key with the OpenSSL:

```
openssl rsa -in server_key_with_passphrase.pem -out server_key.pem
```

> Note: This is needed since we want the server to start automatically without administrator interaction.

Append any intermediate CA certificates to the server certificate:

```
cat ../sub.class1.server.sha2.ca.pem >> server_cert.pem
```

> The certificates must be in PEM format and must be sorted starting with the subject's certificate (actual client or server certificate), followed by intermediate CA certificates if applicable, but *excluding* the
> highest level (root) CA.

