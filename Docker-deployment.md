If you wish to run CALDERA from a Docker container, execute the commands below.

1. Build a container from the latest changes.
```
docker build . -t caldera:server
```

2. Run the docker caldera server
```
docker run -p 8888:8888 caldera:server
```