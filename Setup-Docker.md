Requirements:
- [git](https://git-scm.com/) must be installed
- trained models must exist in eve/bot/models (see [Training the models](Training-the-models) for further information)

To setup and run EVE using Docker, first install Docker for your platform [as described in the Docker guidelines](https://docs.docker.com/install/). Then clone the repository using git, cd into the repository directory and build the Docker image with:

```sh
docker build -t eve .
```

After the build succeeded, you can create and run a new EVE container using:

```sh
docker run -p 8080:8080 eve
```

EVE will now be available at http://localhost:8080. To create a new account, visit http://localhost:8080/register.