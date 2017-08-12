You can either install locally or in a docker container or virtualenv
# Docker 

## Motivation

1. you do not want to have conflicts due to versioning and have to reinstall things each time something screws up. If your drivers break, CUDA is sending weird messages, tensorflow does not play along, you installed some crap from github and it deleted half of your /usr/lib, your cat typed $ sudo cd / ; rm -rf * ...Whatever the cause, no worries. Just reboot the container from scratch, all your stuff will be there in about 5 seconds.

2. You do not need to provide installation instructions or explain or even remember yourself what you used. Dockerfiles are self-contained. As long as at some point you added what you installed there to the bottom of the Dockerfile, next time you reset the container it will be there - even if you do it on another machine 5 years from now.

3. On the other hand, virtualenv retains many of the advantages of the Docker containers while being easier to setup. They however are not self-contained.

## Virtualenv Installation
```
apt-get install python3-pip
python3-pip install virtualenv
#assuming you want to call your directory research
virtualenv --system-site-packages -p python3 research 
source research/bin/activate
```
At this point you should see something like this in your terminal:
```
(research) dainis@cheburashka:~$
```
Now install tensorflow:
```
pip3 install --upgrade tensorflow-gpu
```
Each time you use tensorflow (or anything in this virtualenv), you must get into it by activating.

## Docker Installation
```
#Extras needed for Ubuntu 14.04 and not 16.04:
sudo apt-get update
sudo apt-get install \
    linux-image-extra-$(uname -r) \
    linux-image-extra-virtual

#get and install docker
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo apt-key fingerprint 0EBFCD88
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt-get update
sudo apt-get install docker-ce
sudo docker run hello-world

#Configure to start on boot (not needed in Ubuntu 16.04 and higher)
sudo systemctl enable docker

#If hellow world worked, docker has been installed. Now, we do not want to have to sudo for everything. Docker #makes use of sockets which are owned by root. So post install, do the following:
sudo groupadd docker
sudo usermod -aG docker $USER

#Log out and log back in so that your group membership is re-evaluated.
docker run hello-world

#If all is OK hello world will run.
#Now install nvidia-docker:
wget -P /tmp https://github.com/NVIDIA/nvidia-docker/releases/download/v1.0.1/nvidia-docker_1.0.1-1_amd64.deb
sudo dpkg -i /tmp/nvidia-docker*.deb && rm /tmp/nvidia-docker*.deb

# Test nvidia-smi
nvidia-docker run --rm nvidia/cuda nvidia-smi
```

Take a look at the [general docker commands to see how to build/start/stop the container](https://github.com/dainis-boumber/av-feature-generator/wiki/Docker-container-setup)

## PyCharm setup

You can run code and dub inside the container using PyCharm Professional Edition (and most real IDEs). For PyCharm you need to get `docker-compose` and you may (or may not, depends on different factors) need `docker-machine`:
```
sudo pip install docker-compose

curl -L https://github.com/docker/machine/releases/download/v0.12.2/docker-machine-`uname -s`-`uname -m` >/tmp/docker-machine &&
chmod +x /tmp/docker-machine &&
sudo cp /tmp/docker-machine /usr/local/bin/docker-machine
```

Go to File>Settings>Docker in PyCharm. Click on docker, make sure all looks reasonable (I just used defaults). G to *Intepreter* and select `Docker Compose` as you interpreter, set remote interpreter path to `python3` instead of `python`. Use the `nvidia-docker-compose.yaml` file I made for you. 

If you got lost amongst all the GUI,  follow these instructions:

https://www.jetbrains.com/help/pycharm/docker.html

They are for Mac, but the differences are described here

https://www.jetbrains.com/help/pycharm/build-execution-deployment.html

You are done.

If something does not work keep in mind this is just convenience stuff. All you *really* have to do is install PyCharm inside the Docker container, too, and tell it's debugger to run as a server on certain port. Now tell your PyCharm on host to connect it's debugger to that port. You are good to go again. More info here:

https://www.jetbrains.com/help/pycharm/remote-debugging.html

## Local installation

It may seem easier but dependency and library versioning is all up to you then. That is why I strongly recommend against this option. You at the very least need the correct drivers, python3, CUDA and:
```
tensorflow 1.2 or higher
scikit-learn
spacy
numpy
```
