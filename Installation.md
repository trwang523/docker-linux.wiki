1. curl -sSL https://get.docker.com | sh
#install docker-machine and docker-compose from https://docs.docker.com/ or from following way
2. install docker-machine (https://github.com/docker/machine/releases): curl -L https://github.com/docker/machine/releases/download/v0.16.2/docker-machine-`uname -s`-`uname -m` >/tmp/docker-machine &&
    chmod +x /tmp/docker-machine &&
    sudo cp /tmp/docker-machine /usr/local/bin/docker-machine
3. install docker-compose (from https://github.com/docker/compose/releases): curl -L https://github.com/docker/compose/releases/download/1.25.4-rc2/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
4 Editor, Visio Studio code