Missing stylesheets in your local Argo docker container?  Try this:

```
bin/rake assets:clobber # your localhost
docker-compose run --rm web bin/rake assets:clobber # your local docker container that is running
```