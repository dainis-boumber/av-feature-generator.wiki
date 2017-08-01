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
nvidia-docker run -it -d --net=av-feature-generator -v <full-path-to-repo>/ae-feature-generator:/root/ae-feature-generator --name ae-feature-generator -p 6006:6006 ae/feature-generator
```

### Restart/stop/remove
```
nvidia-docker restart ae-feature-generator
docker stop ae-feature-generator
docker rm ae-feature-generator
```