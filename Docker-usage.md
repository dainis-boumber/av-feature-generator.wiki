### Create the network
Not needed if created previously. Needed for tensorboard.
```
docker network create --driver bridge av-feature-generator
```

### Build container
Got to `./docker` from the root of the repo and do
```
docker build -t av/featue-generator -f Dockerfile.av-feature-generator.txt
```

### Run container. `-v` allows you to mount whatever directory you want. Be careful, you are root!
```
nvidia-docker run -it -d --net=av-feature-generator -v <full-path-to-repo>/av-feature-generator:/root/av-feature-generator --name av-feature-generator -p 6006:6006 av/feature-generator
```

### Restart/stop/remove
```
nvidia-docker restart av-feature-generator
docker stop av-feature-generator
docker rm av-feature-generator
```