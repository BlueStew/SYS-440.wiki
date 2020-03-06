# Privacy Technology Project

[TOR](https://www.torproject.org/) is a free and open-source software for enabling anonymous browsing of the internet. The name is derived from an acronym for the original software project name, "The Onion Router".  Specifically, the onion part comes from the way TOR handles traffic.  By layering packets in multiple layers of encryption as packets pass through a series of relays, TOR enables anyone to anonymously browse and download files on the internet.

[OnionShare](https://onionshare.org/) is an open source tool that shares files of any size securely and anonymously. It creates a web server on your system in the form of a .onion site and is accessible through the Tor Browser.

https://www.expressvpn.com/blog/share-files-securely-and-anonymously-with-onionshare-2/

# Project Overview

For this project, we set up an onion service, a file server running on the TOR network that can be used to anonymously share files with either a select few or the wider public.

By taking advantage of TOR networking, files uploaded in the share aren't directly surveilled or indexed like they would be with services like Google Drive or Dropbox, making the files almost completely private from any prying eyes.

### Onion Routing
The multi-layered transport protocol in which the application is based on:
![](https://miro.medium.com/max/800/1*tXAG0wU8b9JF7fidV_-rgg.png)
Source: https://upload.wikimedia.org/wikipedia/commons/thumb/e/e1/Onion_diagram.svg/800px-Onion_diagram.svg.png 


### TOR Network
How traffic is made anonymous via TOR Browser:
![](https://images.theconversation.com/files/121643/original/image-20160508-2544-1pfrpgv.png?ixlib=rb-1.1.0&q=45&auto=format&w=754&fit=clip) 


### OnionShare
Once installed, the program will connect to the TOR network. In the GUI you can drag/upload your files and select "Start Sharing" to generate the random onion URL. The web server automatically disables sharing once the files are downloaded by the recipient and will terminate the site.  
![](https://1.bp.blogspot.com/-gAU3aKq_W5M/XG6Z2DJQipI/AAAAAAAACVw/RdX7I2oECdEW95-Z1FX2m-04XAbSoEflgCLcBGAs/s1600/onionshare.png) 

[Demo](https://drive.google.com/file/d/1fBBzSM1ah4STzM9iMMNQlbCyx5308GEV/view?usp=sharing) 


## Build
$ sudo apt-get update  
`hello world`

$ sudo apt-get install onionshare
 
# References
* https://www.whonix.org/wiki/OnionShare
* https://www.2daygeek.com/onionshare-secure-way-to-share-files-sharing-tool-linux/

