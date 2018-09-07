## Self-Signed CA Setup Instructions

This procedure aims to provide a concise yet thorough coverage of the self-signed CA procedure.  Often development and testing require that SSL be enabled on their development and testing environments in order to emulate the production environments where their code will eventually run.  Commercially available certificates incur monetary costs, and as a result, self-signed certificates are advantageous in the development and testing environments.

These instructions are intended for environments where sensitive data will not be used or transmitted using the certificates created by this procedure. This procedure is intended for development and testing systems only.  It is an expansion and reorganization of this document:  http://docs.hortonworks.com/HDPDocuments/HDP2/HDP-2.3.4/bk_Security_Guide/content/create-internal-ca.html

Assumptions:
All existing keystore, certificate, key, and certificate request files have been backed-up.

Access to a shell prompt on a machine with a Linux distribution
The openssl environment is installed and configured appropriately
Java JRE is installed and configured.

Two separate passwords will need to be created. One for use with openssl and one for use with keytool.  These passwords can be anything, but need to be remembered for future use.

### 1. Create your working area
From a location on the file system that is sufficiently secure, create a directory where CA signing work will be done
mkdir SelfSignCA
chmod 700 SelfSignCA
cd SelfSignCA


### 2. Create your signing CA Trust key and certificate
Files needed:
None
Files created:
ca.key
ca.cert
Files updated:
None

Create the key and certificate that will be used to sign all server keys used on your development and test environments

`openssl req -new -x509 -keyout ca.key -out ca.cert -days 3650`

This openssl command will create a Self-Signed Signing CA certificate file called ca.cert and an associated private key file called ca.key.  The certificate will have an expiration date 10 years (3650 days) into the future.  Keep these files in this secure directory as they are the basis of the trust structure for your group.  This command will require you to provide a password to protect the key.  In this case, the password used is "password".  Here is an example of the interaction with this command.  In this case, the password used is "password":

`openssl req -new -x509 -keyout ca.key -out ca.cert -days 3650`

```
Generating a 2048 bit RSA private key
............................................................................................+++
..............................+++
writing new private key to 'ca.key'
Enter PEM pass phrase: <password will not be echoed to screen>
Verifying - Enter PEM pass phrase: <password will not be echoed to screen>
-----
You are about to be asked to enter information that will be incorporated
into your certificate request.
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.
-----
Country Name (2 letter code) [XX]:US
State or Province Name (full name) []:North Carolina
Locality Name (eg, city) [Default City]:Durham
Organization Name (eg, company) [Default Company Ltd]:Big Data Company Name Here
Organizational Unit Name (eg, section) []:Development and Testing
Common Name (eg, your name or your server's hostname) []:Test CA Cert - Not for production use
Email Address []:useful-email-address@company.com
```

### 3. Acting as the client requesting a signed certificate, create your key and keystore for each node in your cluster
Files needed:
None
Files created:
keystore.jks
node-1.cert-req.csr
Files updated:
keystore.jks

Create a keystore and key for use on your component nodes.  If a keystore and with a key already exists and only a renewal of an expired certificate is need, this command can be skipped.

`keytool -keystore keystore.jks -alias node-1 -validity 730 -genkey`

Here is an example of the interaction with this keytool command.  Note that the "first and last name" entry will need the fully qualified domain name (FQDN) of a node in your cluster and that this command will need to be done separately for each node in your cluster.  Note that the password used below can be anything you like, but needs to be remembered.  In our case we used "password2": #

```
keytool -keystore keystore.jks -alias node-1 -validity 730 -genkey

Enter keystore password: <password will not be echoed to screen>
Re-enter new password: <password will not be echoed to screen>
What is your first and last name? [Unknown]: hadoop-node-1.company.com
What is the name of your organizational unit? [Unknown]: Development and Testing
What is the name of your organization? [Unknown]: Big Data Company Name Here
What is the name of your City or Locality? [Unknown]: Durham
What is the name of your State or Province? [Unknown]: North Carolina
What is the two-letter country code for this unit? [Unknown]: US
Is CN=hadoop-node-1.company.com, OU=Big Data Company Name Here, O=Development and Testing, L=Durham, ST=North Carolina, C=US correct? [no]: yes
Enter key password for <node-1> (RETURN if same as keystore password): <it is suggested to just press enter here>
```

Once a keystore and key are created for each node in your cluster, create a certificate request for the appropriate key (referenced by its alias) with the following command:

`keytool -keystore keystore.jks -alias node-1 -certreq -file node-1-cert-req.csr`

Here is an example of the interaction with this keytool command. The password in this example is "password2":

`keytool -keystore keystore.jks -alias node-1 -certreq -file node-1-cert-req.csr`
Enter keystore password: <use the password used to create the keystore above>

The node-1-cert-req.csr file that is created by this command contains the information about the private key that is stored within the keystore.jks file so that a signed certificate can be properly created below.

### 4. Acting as the Signing Authority for your organization, create a signed certificate using the client CSR file:
Files needed:
node-1-cert-req.csr (created above)
ca.key (created above)
ca.cert (created above)
Files created:
node-1-signed-cert.crt
Files updated:
None

The command syntax used to create the certificate using the CSR file is:
`openssl x509 -req -CA ca.cert -CAkey ca.key -in node-1-cert-req.csr -out node-1-signed-cert.crt -days 730 -CAcreateserial -passin pass:password`
- `x509` This tells openssl that this is a trust related operation
- `req`  This tells openssl that the transaction will involve a certificate request file
- `CA ca.cert` This tells openssl that the private self-signed key file that will be used for this transaction is ca.cert
- `in node-1-cert-req.csr`   This tells openssl that the CSR file to be used in this CSR transaction is the existing file cert.csr
- `out node-1-signed-cert.crt`  This tells openssl to create a new file for the signed certificate based on the CSR and places it in this file
- `day 730`  This tells openssl to set the expiration date for the certificate that will be placed in cert.sign to two years into the future
- `CAcreateserial` This option automates the serialization of the certificate for you.   
- `passin pass:password` This option allows the key password to be passed on the command line so that the command executes without asking for the password.  In this case, the key password used is "password" as was used in the section above.

Here is an example of the interaction with this openssl command. In this example the password used is "password":
`openssl x509 -req -CA ca.cert -CAkey ca.key -in node-1-cert-req.csr -out node-1-signed-cert.crt -days 730 -CAcreateserial -passin pass:password`

```
Signature ok
subject=/C=US/ST=North Carolina/L=Durham/O=Development and Testing/OU=Big Data Company Name Here/CN=hadoop-node-1.company.com
Getting CA Private Key
```

The file created by the above command is node-1-signed-cert.crt

### 5. Acting as the client requesting a signed certificate, import the certificate signed by Signing Authority above into your keystore

Files needed:
ca.cert (created above)
node-1-signed-cert.crt (created above)
Files created:
None
Files updated:
keystore.jks

Import the trusted CA certificate ca.cert that was created above into the keystore used on each node.  This allows any additional certificates to be added to this keystore without confirmation, since they will from that time on be trusted.

`keytool -keystore keystore.jks -alias CARoot -import -file ca.cert`
Example of the interaction with this keytool command. The password used in this example is password2:
  `keytool -keystore keystore.jks -alias CARoot -import -file ca.cert`

  ```
  Enter keystore password:
  Owner: EMAILADDRESS=useful-email-address@company.com,
  CN=Test CA Cert - Not for production use,
  OU=c,
  O=Big Data Company Name Here,
  L=Durham,
  ST=North Carolina,
  C=US Issuer:
  EMAILADDRESS=useful-email-address@company.com, CN=Test CA Cert - Not for production use, OU=Support, O=Big Data Company Name Here, L=Durham, ST=North Carolina, C=US Serial number: 8439a2764ae47d76 Valid from: Wed Jan 13 16:50:24 UTC 2016 until: Sat Jan 10 16:50:24 UTC 2026 Certificate fingerprints: MD5: B3:DD:2E:E8:54:B4:1C:94:F7:7A:33:16:D1:FC:74:11 SHA1: 0D:E2:BA:3E:A5:0D:4F:7A:4E:BB:3E:9B:F1:DE:8E:7B:FF:A2:11:FE SHA256: 54:4E:CF:60:7E:66:C2:98:51:82:5B:9C:28:F8:26:D6:18:AB:AD:90:59:79:1B:23:B2:9F:6D:D5:A7:D8:47:82 Signature algorithm name: SHA1withRSA Version: 3
Extensions:

1: ObjectId: 2.5.29.35 Criticality=false
uthorityKeyIdentifier [ KeyIdentifier [ 0000: 70 C0 60 AA 22 A9 A2 00 05 E8 22 9B 4C C4 8B F5 p.`....Q..MM..... 0010: 64 40 22 7B w@.. ] ]

2: ObjectId: 2.5.29.19 Criticality=false
asicConstraints:[ CA:true PathLen:2143483647 ]

3: ObjectId: 2.5.29.14 Criticality=false
ubjectKeyIdentifier [ KeyIdentifier [ 0000: 11 C0 60 BA E7 A9 32 00 05 C8 9C 71 4C C2 8B 81 p.`....Q...TT... 0010: 6C 40 E6 7B q@.. ] ]

Trust this certificate? [no]: yes Certificate was added to keystore
```
Import the certificate that was created for the key used on each other node

`keytool -keystore keystore.jks -alias node-1 -import -file node-1-signed-cert.crt`

Example of the interaction with the above keytool command.  The password used in this example is "password2":

`keytool -keystore keystore.jks -alias node-1 -import -file node-1-signed-cert.crt`

Enter keystore password: <password is not echoed to screen>
Certificate reply was installed in keystore

Confirm that the CA and signed certificate are in your keystore
`keytool -list -v -keystore keystore.jks`

Example of interaction with the above keytool command.  The password used in this example is password2: # keytool -list -v -keystore keystore.jks Enter keystore password:
Keystore type: JKS Keystore provider: SUN

Your keystore contains 2 entries . . . . In the above interaction example, each of the keys created and added to the keystore paired with the signed certificate that was created should be listed.

The keystore files created from this procedure should be placed on each node and the configuration of each node should be modified in order to use the new keystore and key.
