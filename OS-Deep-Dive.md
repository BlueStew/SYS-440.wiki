# Privacy Technology Project

[TOR](https://www.torproject.org/) is a free and open-source software for enabling anonymous browsing of the internet. The name is derived from an acronym for the original software project name, "The Onion Router".  Specifically, the onion part comes from the way TOR handles traffic.  By layering packets in multiple layers of encryption as packets pass through a series of relays, TOR enables anyone to anonymously browse and download files on the internet.

[Tails](https://tails.boum.org/) is a live operating system that aims to preserve your privacy and anonymity, and helps you to:
use the Internet anonymously and circumvent censorship;
all connections to the Internet are forced to go through the Tor network;
leave no trace on the computer you are using unless you ask it explicitly;
use state-of-the-art cryptographic tools to encrypt your files, emails and instant messaging.

It is a complete operating system designed to be used from a USB stick or a DVD independently of the computer's original operating system and is based off of Debian GNU/Linux.

# OS Security Feature

The security feature that i'll be focusing on is the ability for Tails to route all network traffic through TOR

[Demo](https://drive.google.com/file/d/1fBBzSM1ah4STzM9iMMNQlbCyx5308GEV/view?usp=sharing) 

# Build

The build instructions vary from platform to platform but for myself, I set up Tails in a VM.
To do this
1. Download https://tails.boum.org/install/index.en.html
2. Create a virtual disk and mount the Tails ISO
3. Boot into Tails
4. That's it.  Tails will automatically connect and route all traffic through Tor.

# References
* https://tails.boum.org/
* https://www.torproject.org/


