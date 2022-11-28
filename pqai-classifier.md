# PQAI [service]

What does this service do?

How is it used in the real world?

## Code organization

```
root
  |-- core
  |-- assets
  |-- tests
        |-- test_server.py
        |-- test_
  |-- main.py
  |
  |-- requirements.txt
  |-- Dockerfile
  |-- docker-compose.yml
  |-- deploy.sh
```

## Core modules

### Module 1

### Module 2

## Assets

The assets required to run this service are stored in the `/assets` directory.

When you clone the Github repository, the `/assets` directory will have nothing but a README file. You will need to download actual asset files as a zip archive from the following link:

```
https://https://s3.amazonaws.com/pqai.s3/public/assets-pqai-classifier.zip
```

After downloading, extract the zip file into the `/assets` directory.

(alternatively, you can also use the `deploy.sh` script to do this step automatically - see next section)

The assets contain the following files/directories:

* `xyz.txt`

## Deployment

Prerequisites

* Linux
* Git
* Docker

The easiest way to get this service up and running on your local system is to follow these steps:

1. Clone the repository

   ```
   git clone https://github.com/pqaidevteam/pqai-[service].git
   ```

2. Using the `env` template in the repository, create a `.env` file and set the environment variables.

   ```
   cd pqai-[service]
   cp env .env
   nano .env
   ```

3. Run `deploy.sh` script.

   ```
   chmod +x deploy.sh
   bash ./deploy.sh
   ```

This will create a docker image and run it as a docker container on the port number you specified in the `.env` file. 

Alternatively, after following steps (1) and (2) above, you can use the command `python main.py` to run the service in a terminal.

## Service dependency

This service is dependent on the following other services:

* pqai-

## Dependent services

The following services depend on this service:

* pqai-

## References