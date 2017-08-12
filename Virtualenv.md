Virtualenv allows you to isolate python packages from each other. This way you can have different versions of tensorflow or any other library without problems.

### Basic instructions

```
apt-get install python3-pip
python3-pip install virtualenv
#assuming you want to call your directory research
virtualenv --system-site-packages -p python3 research 
source research/bin/activate
```