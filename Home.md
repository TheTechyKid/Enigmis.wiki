## Welcome to the Enigmis wiki!

Enigmis is cipher program that Encrypts and Decrypts different ciphers.
The program currently includes the following encryption ciphers:
* Caesar Cipher
* Vigenère Cipher
* One time pad Cipher

### Caesar Cipher
In cryptography, a Caesar cipher, also known as Caesar's cipher, the shift cipher, Caesar's code or Caesar shift, is one of the simplest and most widely known encryption techniques. It is a type of substitution cipher in which each letter in the plaintext is replaced by a letter some fixed number of positions down the alphabet.

``` python
Caesar.Encrypt(msg="GOTOPARK", shift=3)
```

### Vigenère Cipher
The Vigenère cipher is a method of encrypting alphabetic text by using a series of interwoven Caesar ciphers, based on the letters of a keyword. It employs a form of polyalphabetic substitution. First described by Giovan Battista Bellaso in 1553, the cipher is easy to understand and implement, but it resisted all attempts to break it until 1863, three centuries later.

```python
Vigen.Encrypt(msg="GOTOPARK", key="BluePoo")
```

### One Time Pad Cipher
In cryptography, the one-time pad (OTP) is an encryption technique that cannot be cracked, but requires the use of a single-use pre-shared key that is not smaller than the message being sent. In this technique, a plaintext is paired with a random secret key (also referred to as a one-time pad). Then, each bit or character of the plaintext is encrypted by combining it with the corresponding bit or character from the pad using modular addition.

```python
OTpad.Encrypt(msg="GOTOPARK", Kylngth=30, shwky=True)
```

Tough Level
* Caesar 🟩🟩
* Vigenè🟨🟨🟨🟨🟨🟨🟨
* OTpad  🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥🟥