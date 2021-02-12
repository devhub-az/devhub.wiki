### Required:
- Docker
- Linux or Make installed in windows

### Github
- Download the source code from the link above. Make sure to use the latest develop branch from github.
```console
 git clone https://github.com/hose1021/DevHub.git
```

### Localy
#### Change lines in `.env.example`
`DB_HOST=127.0.0.1` to `DB_HOST=mysql`

* Copy .env.example to .env

#### Install project and run
```console
 make init
```
#### If devhub installed just run server
```console
 make up
```
#### For stop server
```console
 make down
```
#### Restart server
```console
 make restart
```


### Getting Into Website
Now you can connect to website with link 127.0.0.1:8090

If there are any questions please join our [Telegram](https://t.me/devhub_chat) or ask us on [Github Discussion](https://github.com/hose1021/DevHub/discussions).