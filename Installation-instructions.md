You can either install locally or in a docker container (strongly recommended).

# Docker 
```
#Extras needed for Ubuntu 14.04 and not 16.04:
sudo apt-get update
sudo apt-get install \
    linux-image-extra-$(uname -r) \
    linux-image-extra-virtual

#Install:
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

#If hellow world workd, docker has been installed. Now, we do not want to have to sudo for everything. Docker #makes use of sockets which are owned by root. So post install, do the following:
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

Take a look at the [general docker commands to see how to build/start/stop the container](https://github.com/dainis-boumber/av-feature-generator/wiki/Docker-commands)

You can run code and dub inside the container using PyCharm Professional Edition (and most real IDEs). For PyCharm you need to get `docker-compose`:
```
sudo pip install docker-compose
```

Go to File>Settings>Docker in PyCharm and take things from there. Make sure you connect through Unix socket.

## Local installation

It may seem easier but dependency and library versioning is all up to you then. That is why I strongly recommend against this option. You at the very least need the correct drivers, CUDAa and:
```
tensorflow 1.2 or higher
scikit-learn
spacy
```
