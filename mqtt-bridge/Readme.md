# Run a MQTT server and Bridge to the Simple GPS-Data Server

Projects like Owntracks (e.g. APP) send the GPS data to a MQTT server. In order to get these data stored and visualized, a bridge code subscribes to the data and sends the data to the TCP-Bridge.

This dockerized version starts a Mosquitto server and runs the bridge code (Golang program) in a separate container.

The MQTT configuration is done in the corresponding `config` directory.
Parameters are configurated in`docker-compose.yml` by changing the environment variables.

## Encrypting the payload
The Owntracks client allows to encrypt the payload, e.g. the GPS data. This requires to enter a pre-shared key in the client. Only a single key can used for all client devices. 
The PSK has to be known by the bridge code and has to be entered as a parameter in `docker-compose.yml` (`PSK_ENC`). 

## Enable HTTPS for MQTT Broker (port 8883)
This requires an corresponding certificatefor the domain (e.g. gps.example.tld). This is in principle already existing, since the 
Simple-GPS-Server is obtaining a Lets Encrypt certificate via `traefik`. In `docker-compose.yml` this is achieved by
```
    labels:
        - "traefik.enable=true"
        - "traefik.http.routers.gps.rule=Host(`gps.${DOMAIN:-example.tld}`)"
        - "traefik.http.routers.gps.entrypoints=websecure"
        - "traefik.http.routers.gps.tls=true"
        - "traefik.http.routers.gps.tls.certresolver=leresolver"
        - "traefik.docker.network=webnet"
```
The enclosed certificate dump container (its just the entrypoint script) places the certificate and the private key into the MQTT `config` directory. 
