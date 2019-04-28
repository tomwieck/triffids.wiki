# Working on the backend server

## Connecting to the server.

This is only possible with use of an SSH key installed on the server. Contact Tim if needed. There is no password access.

Once signed in, home directory is `/home/triffids`.

## Server side front end install

The front end site is delivered via `nginx` and the site is served from `~/app/triffids/dist/'.

Currently the code is pulled out of the Github repository:

```
$ cd app/triffids
$ git status
$ git pull
$ npm run build
```

## Server side backend

The backend Python code is in `~/app/triffids/server/` and is served using `uWSGI`, a web server gateway interface that acts as the front for the python server.

The server can be restarted if needed with `sudo triffidsapi.sh restart`. Other commands available are `status`, `stop` and `start`. Although this is a sudo command, no password will be needed.

## Other
