To generate keystore and keypair, use the java keytool command to generate a key pair (ensure jdk path is set in environment variable).

![](https://user-images.githubusercontent.com/225936/105094296-b20a0880-5a69-11eb-8ade-3be46be2d798.png)

* alias — to uniquely identify the generated keypair entry within the generate keystore. 
* keyalg — Public key algorithm. 
* keystore — name for the keystore file generated. 
* keysize — Size (a measure of strength) of the generated public key. can be 2048 to least and can be set to 4096 for better security (to further reduce the possibility of an attacker guessing your keys).
* provide necessary details as per your need