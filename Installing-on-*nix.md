### Downloading xsBot

In order to run xsBot, you need to **download** it. This is because you are executing files, obviously...

#### Archive
Download xsBot from [serv.youneeda.pw/xsbot/xsbot-v0.1.zip](https://serv.youneeda.pw/xsbot/xsbot-v0.1.zip) and unzip, or execute the following commands:
```
wget https://serv.youneeda.pw/xsbot/xsbot-v0.1.zip
unzip xsbot-v0.1.zip
cd xsbot-v0.1
```

#### Git

Alternately, you can also clone xsBot by using:
```
git clone https://github.com/xshotD/xsbot
cd xsbot
```

### Installing Dependencies

All of xsBot's python dependencies are stored in the `requirements.txt` file, and can be installed with pip.

But first, you will need `git`, `python3.4-dev` and `libenchant1c2a`, `libxml2-dev`, `libxslt-dev` and `zlib1g-dev`. Install these with your system's package manager.

For example, on a Debian-based system, you could use:
```
[sudo] apt-get install -y python3.4-dev git libenchant-dev libxml2-dev libxslt-dev zlib1g-dev
```

Now we can install a python3.4 version of pip using the following command:
```
curl -Ls https://bootstrap.pypa.io/get-pip.py | [sudo] python3.4
```

Note that you need a **python 3.4** version of pip, which is why we recommend using get-pip.py rather than installing python-pip or python3-pip in your system's package manager.

Finally, install the python dependencies using `pip` using the following command in the xsBot directory:
```
pip install -r requirements.txt
```
P.S. If you're using a Debian-based system, add `sudo -H` to the pip install command. Like this:
```
sudo -H pip install -r requirements.txt
```
P.P.S. If you have 512 MB of RAM you will fail at compiling LXML. (From my perspective.) If you don't want to compile LXML due to RAM constraints, you can install LXML on your package manager (some distros).
For the LXML package on Debian-based systems:
```
sudo apt-get install python3-lxml
```
