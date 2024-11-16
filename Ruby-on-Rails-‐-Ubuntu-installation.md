Getting started: https://guides.rubyonrails.org/getting_started.html

skipping the above; trying metasmoke's included Dockerfile:

```
docker build -t metasmoke-local .
docker run --rm -it -p5000:5000 -p8080:8080 --name metasmoke metasmoke:latest
...
 > [15/21] RUN gem install bundler:
67.21 ERROR:  Error installing bundler:
67.21   The last version of bundler (>= 0) to support your Ruby & RubyGems was 2.4.22. Try installing it with `gem install bundler -v 2.4.22`
67.21   bundler requires Ruby version >= 3.0.0. The current ruby version is 2.7.8.225.
```

Fixed that, then:
```
 > [16/21] RUN bundle update --bundler:
2.025 Could not locate Gemfile
```

Ran: `cp ../../metasmoke/Gemfile .`

... then:

```
 > [16/21] RUN bundle update --bundler:
2.140 This Bundle hasn't been installed yet. Run `bundle install` to update and
2.140 install the bundled gems.
```

Added a "bundle install" above that line; kept the one below it.

Then:
```
...
 => ERROR [19/22] RUN ./createdb                                                                                                                       2.8s
------
 > [19/22] RUN ./createdb:
1.656 /bin/sh: 1: ./createdb: not found
------
Dockerfile:51
```

Copied the createdb file in.

Could remove the second "RUN gem bundle install", I think it's redundant.


***
```
docker build -t metasmoke-local -f Dockerfile.jeff .
 > [18/21] RUN ./createdb:
1.479 ./createdb: No files matching import/*.rdb.gz

```

```
rmdir import
docker build -t metasmoke-local -f Dockerfile.jeff .
```

SUCCESS FINALLY