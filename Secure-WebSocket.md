Check your OpenSSL version:

```
C:\Users\oberstet>openssl version
OpenSSL 1.0.1f 6 Jan 2014
```

> If running on Windows, make sure you start the command shell "as administrator". It seems OpenSSL requires this at least during key generation.

## Self-signed Certificate

To create a new server key pair and a self-signed certificate, follow these steps.

### Create key

To create a new key (RSA with 2048 bits):

```
openssl genrsa -out server.key 2048
```

### Create Certificate Request

To create a new certificate signing request ("CSR") for the key generated formerly:

```
openssl req -new -key server.key -out server.csr
```

> Note: to view the contents of a CSR: `openssl req -text -noout -verify -in server.csr`

### Create Certificate

To create a new self-signed certificate (valid for 1 year) from the CSR created formerly:

```
openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt
```
> Note: to view the contents of a certificate: `openssl x509 -text -noout -in server.crt`

### Use Key and Certificate

To use the new key and certificate on your **Crossbar**.io server, move the key and certificate files to the **Crossbar**.io data directory:

```
mv server.key .crossbar
mv server.crt .crossbar
```


## Resources

 * [The Most Common OpenSSL Commands](https://www.sslshopper.com/article-most-common-openssl-commands.html)
