# Unshadow & John the Ripper

**Tools used to crack passwords**

### Usage
`umask 077`

Unshadow the shadow file so that John can read it:

`unshadow <passwd file> <shadow file> > mypasswd'

Then use John to crack the passwords:

'john mypasswd'

### Tips / Issues

* Remember to use sudo for unshadow and john

* You can quit john after a few minutes, because it will switch to brute force mode and will go on indefinitely

### Useful Links

[John the Ripper usage examples](https://www.openwall.com/john/doc/EXAMPLES.shtml)
