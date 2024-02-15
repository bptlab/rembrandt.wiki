# Deployment

Deploy Rembrandt easily using Docker.

## Prerequisites
- Docker (>=v1.25)

## Using Docker Stack
1. Download the compose file: `$ wget https://github.com/bptlab/rembrandt/raw/master/docker-compose.yml`
1. Deploy the service using docker stack: `$ docker stack deploy -c docker-compose.yml rembrandt`

## Using Docker Compose
1. Download the compose file: `$ wget https://github.com/bptlab/rembrandt/raw/master/docker-compose.yml`
1. Deploy the service using docker-compose: `$ docker-compose up`