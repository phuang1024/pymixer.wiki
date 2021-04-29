# Installation

## Linux

In each release, there will be a Debian package `*.deb` file provided.
Download and run `sudo dpkg -i pymixer_0.0-1.deb` to install. Version numbers vary.

You can also build the Debian package by yourself with these commands:
``` bash
git clone https://github.com/HuangPatrick16777216/pymixer.git
cd ./pymixer/build
python3 ./build.py
sudo dpkg -i pymixer_0.0-1.deb   # Version numbers vary
```