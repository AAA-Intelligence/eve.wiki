Requirements:
- A local copy of EVE
- Trained models must exist in `eve/bot/models/` (see [Training the models](Training-the-models) for further information)
- The chat vocabulary used for training the models must be available in `eve/chat-data/`

To setup and run EVE using Docker, first install Docker for your platform [as described in the Docker guidelines](https://docs.docker.com/install/). Then cd into the EVE directory and build the Docker image with:

```sh
docker build -t eve .
```

After the build succeeded, you can create and run a new EVE container using:

```sh
docker create -p 8080:8080 eve | docker start
```

EVE will now be available at http://localhost:8080. To create a new account, visit http://localhost:8080/register.
You can get the id of the created EVE container by executing the `docker ps -a` command.