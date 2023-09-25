## Cannot start service website: OCI runtime create failed
If you receive an error like this

```
jonfroehlich@jonfhome:~/git/makeabilitylabwebsite$ docker-compose up
makeabilitylabwebsite_db_1 is up-to-date
Starting makeabilitylabwebsite_website_1 ... error

ERROR: for makeabilitylabwebsite_website_1  Cannot start service website: OCI runtime create failed: container_linux.go:380: starting container process caused: exec: "./docker-entrypoint.sh": permission denied: unknown

ERROR: for website  Cannot start service website: OCI runtime create failed: container_linux.go:380: starting container process caused: exec: "./docker-entrypoint.sh": permission denied: unknown
ERROR: Encountered errors while bringing up the project.
```

Then you need to update some permissions on your configuration files. Try:

```
chmod 755 docker-entrypoint.sh
```

## standard_init_linux.go:228: exec user process caused: no such file or directory

If you receive an error like:

```
website_1  | standard_init_linux.go:228: exec user process caused: no such file or directory
```

Then the line endings in the shell script are set to CRLF rather than LF (see [StackOverflow post](https://stackoverflow.com/a/52665687/388117)). 

To fix this, open `docker-entrypoint.sh` in VSCode and set the line endings to LF.

## WSL2
If you receive a `PermissionError: [Errno 13] Permission denied: '/code/media/debug.log'` error on localhost, see this [StackOverflow post](https://stackoverflow.com/questions/69575151/permissionerror-errno-13-permission-denied-on-windows-with-wsl2-and-docker).

```
makeabilitylabwebsite-website-1  | ****************** STEP 1/5: docker-entrypoint.sh ************************
makeabilitylabwebsite-website-1  | 1. Collecting static files
makeabilitylabwebsite-website-1  | ******************************************
makeabilitylabwebsite-website-1  | Traceback (most recent call last):
makeabilitylabwebsite-website-1  |   File "/usr/local/lib/python3.8/logging/config.py", line 563, in configure
makeabilitylabwebsite-website-1  |     handler = self.configure_handler(handlers[name])
makeabilitylabwebsite-website-1  |   File "/usr/local/lib/python3.8/logging/config.py", line 744, in configure_handler
makeabilitylabwebsite-website-1  |     result = factory(**kwargs)
makeabilitylabwebsite-website-1  |   File "/usr/local/lib/python3.8/logging/handlers.py", line 148, in __init__
makeabilitylabwebsite-website-1  |     BaseRotatingHandler.__init__(self, filename, mode, encoding, delay)
makeabilitylabwebsite-website-1  |   File "/usr/local/lib/python3.8/logging/handlers.py", line 55, in __init__
makeabilitylabwebsite-website-1  |     logging.FileHandler.__init__(self, filename, mode, encoding, delay)
makeabilitylabwebsite-website-1  |   File "/usr/local/lib/python3.8/logging/__init__.py", line 1147, in __init__
makeabilitylabwebsite-website-1  |     StreamHandler.__init__(self, self._open())
makeabilitylabwebsite-website-1  |   File "/usr/local/lib/python3.8/logging/__init__.py", line 1176, in _open
makeabilitylabwebsite-website-1  |     return open(self.baseFilename, self.mode, encoding=self.encoding)
makeabilitylabwebsite-website-1  | PermissionError: [Errno 13] Permission denied: '/code/media/debug.log'
```

Interestingly, after fixing this by doing the following (per the instructions above)

```
chmod 777 media
mkdir static
chmod -R 777 static/
mkdir website/migrations
chmod -R 777 website/
```

I had to rerun `docker build . -t make_lab` and that broke things again.

So, I ended up opening up a new terminal inside the Docker container as root and resetting the directory permissions (from [Stackoverflow](https://stackoverflow.com/a/49529946/388117)):

```
> docker exec -u root -t -i container_id /bin/bash
root@c6ee57d8d824:/code# chmod -R 777 media
```

Then, from Linux (Ubuntu using WSL2), I had to copy over the media directory:

```
> docker cp media c6ee57d8d824:/code
```

And that changed media from `drwxr-xr-x  2 root root  4096 Sep 15 23:36 media` to `drwxrwxrwx  2 root root  4096 Sep 15 23:36 media`