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
openssl genrsa -out .crossbar/server_key.pem 2048
chmod 600 .crossbar/server_key.pem
```

> A server key must not be protected with a passphrase, since it needs to be loaded unattended. However, you should make sure that file permissions are set so that only the user under which the server starts is able to read the key.

### Create Certificate Request

To create a new certificate signing request ("CSR") for the key generated formerly:

```
openssl req -new -key .crossbar/server_key.pem -out .crossbar/server_csr.pem
```

You must set the "Common Name" (CN) to the fully qualified domain name (or IP address) of the server, e.g. `server23.tavendo.com` (or `62.146.25.40`). Do NOT include a port number - a certificate is always for a server, not a service running on a specific port.

> Note: to view the contents of a CSR: `openssl req -text -noout -verify -in .crossbar/server_csr.pem`

### Create Certificate

To create a new self-signed certificate (valid for 1 year) from the CSR created formerly:

```
openssl x509 -req -days 365 -in .crossbar/server_csr.pem -signkey .crossbar/server_key.pem -out .crossbar/server_cert.pem
```
> Note: to view the contents of a certificate: `openssl x509 -text -noout -in .crossbar/server_cert.pem`

### Use Key and Certificate

To use the new key and certificate on your **Crossbar**.io server, move the key and certificate files to the **Crossbar**.io data directory:

```
mv server.key .crossbar
mv server.crt .crossbar
```

### Diffie-Hellman

To use [Diffie-Hellman](http://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange) based key exchange, you need to generate a parameter file:

```
openssl dhparam -2 1024 -out .crossbar/dhparam.pem
```

See:
 * [OpenSSL man page](http://linux.die.net/man/1/dhparam)
 * [OpenSSL API documentation](http://linux.die.net/man/3/ssl_ctx_set_tmp_dh)

## Certificate Authority

Create a new private key for your CA:

```
openssl genrsa -aes256 -out ca_key.pem 4096
chmod 600 ca_key.pem
```

> As "Common Name" (CN), you could choose something like "Tavendo Certificate Authority". This is different from servers, where CN should be the FQDN, and personal certificates, where the CN should be the Email of the person.

Create a certificate for your CA valid for 10 years:

```
openssl req -new -x509 -days 3650 -extensions v3_ca -key ca_key.pem -out ca_cert.pem
```

View the CA certificate:

```
openssl x509 -in ca_cert.pem -noout -text
```

Create a server certificate signed by your CA:

```
openssl x509 -req -days 365 -CA ca_cert.pem -CAkey ca_key.pem -CAcreateserial \
   -addreject emailProtection -addreject clientAuth -addtrust serverAuth \
   -in .crossbar/server_csr.pem -out .crossbar/server_cert.pem
```

View the server certificate:

```
openssl x509 -text -noout -in .crossbar/server_cert.pem
```

## CA Certificate Import

On Microsoft Windows, both Internet Explorer and Google Chrome use the Windows OS-wide certificate store. Mozilla Firefox uses an own certificate store unrelated to the Windows OS-wide certificate store.

To import your CA certificate on Windows for browsers using the Windows certificate store, rename the CA certificate file to `*.crt` and double click it:

![](https://raw.github.com/crossbario/crossbar/master/docs/shots/windows_cert_import1.png)

start the import wizard:

![](https://raw.github.com/crossbario/crossbar/master/docs/shots/windows_cert_import2.png)

make sure you manually select the "Trusted Root Certificate" store:

![](https://raw.github.com/crossbario/crossbar/master/docs/shots/windows_cert_import3.png)

.. continue ..

![](https://raw.github.com/crossbario/crossbar/master/docs/shots/windows_cert_import4.png)

verify the CA certificate fingerprint:

![](https://raw.github.com/crossbario/crossbar/master/docs/shots/windows_cert_import5.png)


## Resources

 * [The Most Common OpenSSL Commands](https://www.sslshopper.com/article-most-common-openssl-commands.html)
