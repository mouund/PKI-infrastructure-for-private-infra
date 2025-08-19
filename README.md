# PKI infrastructure for private infra

How to create a PKI (Public Key Infra) for your local home lab setup. It will consists mainly in creating a CA (certification authority) and signing whichever certs you need. 

## Creation of the CA key

First you need to create a private key for your CA, it will be used to sign CSRs, you should keep it safe :D
NOte: We use rsa (genrsa) and the Key is only 2048 bit, if you need more secure key use a better algo (eg. ECDSA ) and longer key (e.g 4096).

```sh
$ openssl genrsa -out ca.key 2048
```
Output will be  a file `ca.key`
You can inspect the key using
```sh
openssl rsa -in ca.key -text -noout
Private-Key: (2048 bit, 2 primes)
modulus:
[...]
```
Now let's create the actual certificate for the CA from the `ca.key` file. 
```sh
$ openssl req -new -x509 -key ca.key -subj "/CN=ca" -out ca.crt
```
Output will be the `ca.crt`
You can check the detial of the certificate using
```sh
$ openssl x509 -in ca.crt -text -noout
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            73:7e:a0:bf:3d:38:9f:0d:84:19:e6:1e:1b:aa:90:f3:16:d7:81:6e
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: CN = ca
        Validity
            Not Before: Aug 19 06:58:22 2025 GMT
[...]
```
CA is setup now. Next step is to generate CSR (certificate Signing Request) for all of your server/clients that will be using this CA. We will sign them using the CA

## Signing certs with the CA

I'll call the key/cert `server`, it doesn't matter you can call it whatever you want. 
Create a private key
```sh
$ openssl genrsa -out server.key 2048
```
We will use a configuration server to give DNS names and IP to the certification associated to the host.
Before running the following command, customize DNS and IP, the certificate will be associate to the DNS/IP, you will reach the server using on of those
```sh
cat << EOF > server.conf
[req]
distinguished_name = req_distinguished_name
req_extensions = v3_req
prompt = no
[req_distinguished_name]
CN = home.infra
[v3_req]
keyUsage = keyEncipherment, dataEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names
[alt_names]
DNS.1 = oci-image-home --> customize the DNS name
IP.1 = 192.168.1.15 --> customize the IP
EOF
```
Then create CSR
```sh
openssl req -new -key server.key -subj "/CN=server" -out server.csr -config server.conf
```
Finally, sign it:
```sh
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial  -out server.crt -extensions v3_req -extfile server.conf -days 2000
```

## Install CA cert on clients
TO use the certificates signed by the CA, you have to make the client, server trust this specific CA
TO do so, as roo
```sh
apt-get install -y ca-certificates
cp ca.crt /usr/local/share/ca-certificates
update-ca-certificates
```
Where `ca.crt` is the ca  certificate

Voilà :D