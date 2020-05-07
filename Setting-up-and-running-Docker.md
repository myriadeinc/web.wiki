During development, the [web](https://github.com/myriadeinc/web) repo runs concurrently with the [pickaxe](https://github.com/myriadeinc/pickaxe) repo and the [devtools](https://github.com/myriadeinc/devtools), [sapphire](https://github.com/myriadeinc/sapphire), [diamond](https://github.com/myriadeinc/diamond), [quartz](https://github.com/myriadeinc/quartz), and [emerald](https://github.com/myriadeinc/emerald) gems on Docker.

## Setup
This page currently covers how to set up Docker on Linux.

1. Clone all the repos listed above into a parent folder (i.e. myriade).
2. Install Docker for Linux or Mac. A future todo is to enable support for Docker on Windows Enterprise.
3. Enter the config directory for Docker: `cd devtools/local`
4. Change the environment variables in `config.env`
```
EMERALD_DIR=<full path to Emerald folder>
SAPPHIRE_DIR=<full path to Sapphire folder>
DIAMOND_DIR=<full path to Diamond folder>
PICKAXE_DIR=<full path to Pickaxe folder>
```
5. Export the environment variable for the project root folder:  
`export MYRIADE_ROOT=/dir_to_folder`.  
*note*: Make sure there are no spaces between the environment variable and the path.
6. Set up a docker group and add yourself to it:
```
sudo groupadd docker
sudo usermod -aG docker $USER
```

## Running Docker
In the devtools/local folder, run `make up`

Note that Docker-Compose only takes care of the backend cluster, so you will still need to run `npm run start:dev` to get the frontend up and running.

## Building for production
In the devtools/local folder, run `make dev`