List of commands and procedures for setting up the DOREMUS database from scratch.

This guide is intended to internal use onto EURECOM server named _Rague_.

We will use [Docker](https://www.docker.com/what-docker).

### DB installation

1. Build a virtuoso container as dependency (we use (jplu/virtuoso)[https://github.com/jplu/docker-virtuoso]):
```
docker build -t jplu/virtuoso github.com/jplu/docker-virtuoso`
```
2. Create 2 folder in `/var/docker/virtuoso/doremus/`:
    * `data`, for data files (i.e. Turtles)
    * `config`, for DB files

3. In `config` add a `virtuoso.ini` file with [this shape](https://gist.github.com/pasqLisena/3bf53e2bc777cffcc4d2d199a3f089c5)

4. Create an instance of Virtuoso for DOREMUS
```
docker run -d -p 8888:1111 -p 8870:8890 --restart=unless-stopped -e "USER=semantic" -e "ID=1000" --privileged=true -v /var/docker/virtuoso/doremus/data:/data -v /var/docker/virtuoso/doremus/config:/config --name virtuoso_doremus jplu/virtuoso
```
