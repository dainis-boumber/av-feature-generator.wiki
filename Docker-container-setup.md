### Create the network
Not needed if created previously. Needed for tensorboard.
```
docker network create --driver bridge av-feature-generator
```

### Build container
Got to `./docker` from the root of the repo and do
```
nvidia-docker build -t av/featue-generator -f Dockerfile.av-feature-generator.txt
```

### Create NVIDIA yaml file for PyCharm
```
nvidia-docker-compose -G -f Docker-compose.av-feature-generator.yml 
```

## The next stages are needed if you had not set it up in PyCharm. IDE will do these for you.

### Run container. `-v` allows you to mount whatever directory you want. Be careful, you are root!
```
#replace /media/dainis/DATA/PatternAnalysisLab/Arjun/AV with whatever your full path to repo is

nvidia-docker run -it -d --net=av-feature-generator -v /media/dainis/DATA/PatternAnalysisLab/Arjun/AV/av-feature-generator:/root/av-feature-generator --name av-feature-generator -p 6006:6006 av/feature-generator
```
### Attach to container 
Use nvidia-docker for CUDA, docker for GPU disabled. 
```
nvidia-docker exec -it av-feature-generator bash
```

To detach, simply type `exit`

### Restart/stop/remove
```
nvidia-docker restart av-feature-generator
docker stop av-feature-generator
docker rm av-feature-generator
```

# TMUX

To make navigation without GUI easier, [use tmux](https://github.com/dainis-boumber/av-feature-generator/wiki/tmux) when doing things remotely.