To get started, check out the build.sh and deploy.sh files, they show an example of how you would deploy. 
You can create volumes for data and config with `docker volume create kams-data`. Then you could attach that volume with:
```
docker run -v myvolume:mycontainerdir myimage:latest
```

In this case, you will want to mount storage for /container and /conf. 
During build, the app is placed in /app on the image. Then /app/storage and /app/conf are symlinked to /storage and /conf, so that if you attach storage to those points it will be used by the container.

If you use volumes instead of linking a directory from your host machine, please keep in mind you'll have to exec into it to change the config, or else use `docker cp` to shuffle the config.yml file to and from the volume. Google is your friend.
To exec into a running container:
```
docker exec -it my-kams bash
```