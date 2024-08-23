# ngenCERF-Docker

This project allows the user to launch the full stack for the ngenCERF web application using Docker Compose. This includes:
- The application's frontend UI application server
- The backend services' application server
- A database, based on PostgreSQL

## Requirements

To build and run the ngenCERF stack, you will need the following software installed and running on your system:
- Docker Engine and Docker Compose

You will also need the following repos cloned:
- [ngencerf-server](https://gitlab.sh.nextgenwaterprediction.com/NGWPC/nwm-ngen/ngencerf-server/)
- [nextgen_ui](https://gitlab.sh.nextgenwaterprediction.com/NGWPC/nwm-ngen/nextgen_ui/)

The directory structure should look like this:
```
$ tree -L 1
.
├── data
├── nextgen_ui
├── ngencerf-docker
└── ngencerf-server

```

## Running ngenCERF

To run the ngenCERF applicaton , execute the following command:
```
docker compose up
```
This will give you an instance of:
- ngenCERF web application, running on your system at the address http://localhost:3000.
- ngenCERF services, running on your system at the address http://localhost:8000
- PostgreSQL, running on your system at localhost:5432

To shut all 3 applications down press Ctrl+C or run the command:
```
docker compose down
```

## Troubleshooting

### Executing custom commands in a running container

If there is a need to connect to a container to issue commands from a terminal, perform the following steps:
1. Get a list of the running containers by executing the following command:
```
docker container ls
```
2. Attach a terminal to that container:
```
docker exec -it <container_id> bash
```
3. Execute any needed commands from that terminal.
4. Issue the following command to disconnect:
```
exit
```

## Future Improvements 

- Create separate configurations/environments for development and production