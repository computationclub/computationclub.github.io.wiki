![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/everyone.jpg)

![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/bread.jpg)

## Notes

* A brief history of cryptography
  * [Herodotus](https://en.wikipedia.org/wiki/Herodotus) wrote of secret messages written on wood and covered in wax so that they appeared blank and, more outlandishly, writing a message on someone's head and waiting for their hair to regrow, swallowing balls of silk sealed in wax, invisible ink, etc.
  * Known as [Steganography](https://en.wikipedia.org/wiki/Steganography) (steganos = covered, graphein = to write)
  * Works quite well but has a fundamental weakness: if the message is discovered, all information is revealed
  * So the development of Cryptography (kryptos = hidden), the message is not hidden but its _meaning_ is so it can be intercepted but the information not lost
  * Transposition: where the letters retain their identity but change position, e.g. using a device such as a [scytale](https://en.wikipedia.org/wiki/Scytale)
    * ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/rail-fence.jpg)
  * Substitution: where the letters retain their position but change their identity, e.g. the [Caesar cipher](https://en.wikipedia.org/wiki/Caesar_cipher)
  * To simplify sharing algorithms (e.g. a substitution alphabet), can introduce the idea of a key which helps generate the substitution, e.g. a key word/phrase for the Caesar cipher
  * [Symmetric-key encryption](https://en.wikipedia.org/wiki/Symmetric-key_algorithm) (share the same key)
    * ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/symmetric-encryption.jpg )
  * Attack on substitution cipher if we know the language of the plain text: frequency analysis both of letters and pairs of letters (digrams), trigrams, etc.
* [One-Time Pad](https://en.wikipedia.org/wiki/One-time_pad)
  * ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/one-time-pad.jpg)
  * [XOR](https://en.wikipedia.org/wiki/Exclusive_or) message with key of the same length (XOR is addition modulo 2)
    * ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/xor.jpg)
  * Preserves the randomness completely
  * c = m ^ k
  * m = c ^ k
  * Shannon's ["Perfect secrecy"](https://en.wikipedia.org/wiki/One-time_pad#Perfect_secrecy)
  * Impractical in practice due to key length
* Block ciphers
  * [Electronic Codebook](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation#Electronic_Codebook_.28ECB.29)
    * ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/electronic-codebook.jpg)
    * ![ECB encryption](https://upload.wikimedia.org/wikipedia/commons/c/c4/Ecb_encryption.png)
    * ![ECB decryption](https://upload.wikimedia.org/wikipedia/commons/6/66/Ecb_decryption.png)
  * Padding and [PKCS7](https://en.wikipedia.org/wiki/Padding_%28cryptography%29#PKCS7)
  * The problem with ECB: the same message produces the same ciphertext
  * [Cipher Block Chaining](https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation#Cipher_Block_Chaining_.28CBC.29)
    * ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/cipher-block-chaining.jpg)
    * ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/cbc.jpg)
* The Padding Oracle Attack
  * ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/attack.jpg)
  * ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/padding-1.jpg)
  * ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/padding-2.jpg)
  * ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/padding-attack.jpg)
  * Review CBC and how encryption and decryption works, concentrating on XOR
  * Padding errors
  * Guess the last byte of a block by exploiting padding checks
  * What if there's no explicit padding error? Side-channel attacks still a possibility
  * Real world examples of vulnerabilities

### References

* [Simon Singh, "The Code Book"](http://simonsingh.net/books/the-code-book/the-book/)
* [Dan Boneh, Stanford University, "Cryptography I"](https://www.coursera.org/learn/crypto)
* [Rob Heaton, "The Padding Oracle Attack - why crypto is terrifying"](http://robertheaton.com/2013/07/29/padding-oracle-attack/)
* [Bruce Barnett, "CBC Padding Oracle Attacks Simplified – Key concepts and pitfalls"](https://grymoire.wordpress.com/2014/12/05/cbc-padding-oracle-attacks-simplified-key-concepts-and-pitfalls/)

## Ruby Implementation

* An implementation of the padding oracle attack capable of decrypting a ciphertext encoded with DES and AES with cipher block chaining in Ruby: [`padding-oracles`](https://github.com/mudge/padding-oracles/)
  * ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/cipher.jpg)
  * ![](https://raw.githubusercontent.com/wiki/computationclub/computationclub.github.io/images/2016-08-23/)
