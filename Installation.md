# Installation

Spigoter is compatible both in Linux and Windows, I haven't test it in Mac OS but it shouldn't have any problems, as I'm not writing platform-specific code.

## Dependencies
Ruby >= 2.2.4 version is required.
You'll need to install Java JRE and JDK, Git and Tar.

### Windows
Specifically in Windows, you need to set `SSL_CERT_FILE` enviroment variable to a certificate in order to download plugins via https. You can find the certificate [here](https://raw.githubusercontent.com/bagder/ca-bundle/master/ca-bundle.crt)

## Install
Just install via RubyGems.

`gem install spigoter`