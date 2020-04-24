Missing stylesheets in your local Argo docker container?  Try this:

```
bundle exec rails webpacker:clobber # your localhost
docker-compose run --rm web bin/rake webpacker:clobber # your local docker container that is running
```