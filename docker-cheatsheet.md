### copy from image
```bash
$ docker create -it --name rde-dummy ${imageName} bash
$ docker cp rde-dummy:/usr/rde/${somePath} ${someLocalPath}
$ docker rm -fv rde-dummy
```

### docker push
```bash
// add multiple tag, remember to add latest each time
$ docker tag ${imageId} ${remoteContainerName}:${semverTag}
$ docker tag ${imageId} ${remoteContainerName}:latest

$ docker push ${remoteContainerName}
```

### [docker-compose run](https://docs.docker.com/compose/reference/run/)
```bash
$ docker-compose run --rm ${service} ${command}
```

### inspect tool
https://github.com/wagoodman/dive
```bash
dive <your-image-tag>
dive build -t <some-tag> .
```

### inspect image or container
```bash
docker run --rm -it --entrypoint=/bin/bash name-of-image
docker exec -it name-of-container bash
```

### removal
```
kill all running containers with $ docker kill $(docker ps -q)
delete all stopped containers with $ docker rm $(docker ps -a -q)
delete all images with $ docker rmi $(docker images -q)
```