You can run the website locally on your computer and develop it.

Requirements:

- git ([how to install git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git))
- docker ([how to install docker](https://docs.docker.com/get-docker/))
- docker-compose ([how to install docker-compose](https://docs.docker.com/compose/install/))

To set up your environment to develop this website, clone this repo or your fork.

```sh
$ git clone https://github.com/ASKnetCommunity/PROJECT-NAME
$ cd PROJECT-NAME
```

Then run:

```sh
$ docker compose up -d
```

To check the logs, run this. (Using the `--follow` flag for tail the output.)

```sh
$ docker compose logs --follow
```

Then open your browser at:

- http://localhost:4000

Add pages, documents, data, etc. like normal to test the website's contents. As you make modifications, your site will regenerate and you should see the changes in the browser after a refresh.

To stop the website:

```sh
$ docker compose down
```