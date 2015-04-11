# noxious
noxious is designed to be a secure, decentralized, and anonymous instant messaging platform.

##Anonymous
All communications are conducted between [tor hidden services](https://www.torproject.org/docs/hidden-services.html.en) and never leave the tor network.

##Secure
In addition to the encryption offered by the tor hidden service protocol, all chat messages are
RSA public-key encrypted using a 3072 bit key.  All cryto is handled by native OpenSSL libraries via
the [node ursa module](https://github.com/quartzjer/ursa).

##Platform
noxious is built on the [Atom Shell Framework](https://github.com/atom/atom-shell).

##Screenshot
![noxious screenshot](https://github.com/mattcollier/noxious/blob/screenshots/screenshot1.png)

###Operating System Support

The current version has been tested on 32bit and 64bit version of Debian Linux, OSX 64bit, and Windows 32bit.