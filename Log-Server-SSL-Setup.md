# SSL Basic Setup Guide
## Requirements
* An Already Working Setup!
* CA Issued Cert
  * [PositiveSSL **TESTED**](https://www.positivessl.com/)
  * [RapidSSL **TESTED**](https://www.rapidssl.com/)
  * Other **PAID CERTS** should work as well
* OpenSSL *for the these steps*
* Basic Understanding of JSON and Command Lines

## Optional 
* Bash Shell for a script to  make your life **easier**

## Steps
1. Get your [Certificate Authority](https://en.wikipedia.org/wiki/Certificate_authority) issued Certificate
   * Be sure to yes one that's reputiable (this is including the seller) and follow the standard directions that they give on their site
2. Once you have the certificate you want what's known as a CA Bundle. This will be typically a combination of what's known as the Certificate Authorities Root Cert<sup>1</sup> and likely an Intermediate for your cert<sup>2</sup> 
   * Some providers send this with your certificate as an extra file.
   * Most will require a Google search to find it
3. **BACK UP ALL CERTIFICATES AND KEYS** 
   * **_you are responsible for any lose any loss or damage to them_!**
   * Double ensure it's backed up! Preferably in a second location/directory/folder
4. Convert your **private key** for the _certificate_ (You would have done this in certificate and request to the CA originally)
   1. Open your command line (recommended is a Linux terminal or git bash if you have to do it on Windows)
   2. Run `openssl pkcs8 -nocrypt -in pkey.pem -inform pem -outform der -out pkey.der`
      * You **can/should** change _pkey.pem_to what your key is named already. This might be something related to the domain/site and ending with .key
      * **DO NOT CHANGE THE OUTPUT FILE (pkey.der) IF YOU WANT TO USE THIS GUIDE**
5. Time to create your keystore! 
   1. Open cmd on Windows **or** bash/a shell on Linux/Mac 
   2. Run ``java -cp Log\ Viewer.jar com.coolv1994.utils.KeyConverter $PASS $DOMAIN keystore.jks pkey.der $SITE_CERT $CA_BUNDLE`
      * **$PASS** is the password you want for the storage of the keys! **NOT** A CONNECTION PASSWORD
      * **$DOMAIN** is the full host name that you got the certificate for (ex mc.example.com)
      * **$SITE_CERT** is the certificate for the above example host / domain name
      * **$CA_BUNDLE** is the certificate bundle <sup>Described in step **2** as being the **ROOT* and **INTERMEDIATE** _combined_</sup>
6. Create your truststore! In the same command prompt window you opened in step 5.1 run:
    1. `java -cp Log\ Viewer.jar com.coolv1994.utils.KeyConverter truststore $PASS $DOMAIN truststore.jks $CA_BUNDLE $SITE_CERT`
      * **$PASS** is the password you want for the storage of the trusted certs! **NOT** A CONNECTION PASSWORD
      * **$DOMAIN** is the full host name that you got the certificate for (ex mc.example.com)
      * **$SITE_CERT** is the certificate for the above example host / domain name
      * **$CA_BUNDLE** is the certificate bundle <sup>Described in step **2** as being the **ROOT* and 
7. Enable SSL for the server in your Log Viewer Program
   1. Edit the server and check SSL
8. Open your servers _LogServerConfig.json_ file and edit the values to look like [example here (just the highlighted part)](https://gist.github.com/MatthewM/d2285453bf646405ac78#file-logserverconfig-json-L10-L14)
   * You will likely want to change the password parts on lines 12 and 14 from **changeit** to what you set the passwords to above!
9. **Stop** the log server **completely**
10. Upload the files (keystore.jks and truststore.jks) to the directory of the log server's configs
11. Double check that your keystore and truststore are uploaded as well as the new config
12. Start the log server and test!
    * If you **fully followed** this guide feel free to ask in the the thread on Spigot and CoolV1994 or Fayettemat (wrote the guide) will try to help
    * If you didn't or are using a free cert you are out of luck! **That includes a self-signed cert**!
   