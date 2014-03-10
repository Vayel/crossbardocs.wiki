

Check your OpenSSL version:

```
C:\Users\oberstet>openssl version
OpenSSL 1.0.1f 6 Jan 2014
```

> If running on Windows, make sure you start the command shell "as administrator". It seems OpenSSL requires this at least during key generation.

## Self-signed Certificate

To create a new server key pair and a self-signed certificate, follow these steps:

1. Create a new key

```
openssl genrsa -out server.key 2048
```

2. Create a certificate signing request

```
openssl req -new -key server.key -out server.csr
```

> Note: to view the contents of a CSR: `openssl req -text -noout -verify -in server.csr`

3. Create a self-signed certificate (valid for 1 year)

```
openssl x509 -req -days 365 -in server.csr -signkey server.key -out server.crt
```

View a certificate signing request:

```
openssl req -text -noout -verify -in server.csr
```

```
openssl req -new -key server.key -out server.csr
openssl x509 -req -days 3650 -in server.csr -signkey server.key -out server.crt
openssl x509 -in server.crt -out server.pem
```
https://www.sslshopper.com/article-most-common-openssl-commands.html