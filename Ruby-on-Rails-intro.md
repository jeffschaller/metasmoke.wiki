https://rubyonrails.org/

Active Records make modeling easy.
Databases come to life with business logic encapsulated in rich objects. Modeling associations between tables, providing callbacks when saved, encrypting sensitive data seamlessly, and expressing SQL queries beautifully.


Action Controllers handle all requests.
Controllers expose the domain model to the web, process incoming parameters, set caching headers, and render templates, responding with either HTML or JSON.

Action Views mix Ruby and HTML.
Templates can use the full versatility of Ruby, excessive code is extracted into helpers, and the domain model is used directly and interwoven with the HTML.

Action Dispatch routes URLs.
Configure how URLs connect to the controllers using the routing domain language. Routes expose the bundle of actions that go together as a resource: index, show, new, create, edit, update, destroy.

Doctrine: https://rubyonrails.org/doctrine
The chief accomplishment of Rails was to unite and cultivate a strong tribe around a wide set of heretical thoughts about the nature of programming and programmers.

[Optimize for programmer happiness](https://rubyonrails.org/doctrine#optimize-for-programmer-happiness)
[Convention over Configuration](https://rubyonrails.org/doctrine#convention-over-configuration)
[The menu is omakase](https://rubyonrails.org/doctrine#omakase)
[No one paradigm](https://rubyonrails.org/doctrine#no-one-paradigm)
[Exalt beautiful code](https://rubyonrails.org/doctrine#beautiful-code)
[Provide sharp knives](https://rubyonrails.org/doctrine#provide-sharp-knives)
[Value integrated systems](https://rubyonrails.org/doctrine#integrated-systems)
[Progress over stability](https://rubyonrails.org/doctrine#progress-over-stability)
[Push up a big tent](https://rubyonrails.org/doctrine#big-tent)

Getting started: https://guides.rubyonrails.org/getting_started.html

Ubuntu:
1. sudo apt install ruby
2. sudo apt install ruby-dev
3. sudo gem install rails
4. sudo apt install ruby-bundler ## for "bundle ..."
-- this started going poorly. 
Starting over with https://ubuntu.com/server/docs/how-to-install-and-configure-ruby-on-rails

1. sudo apt install rails ## 0 upgraded, 494 newly installed, 0 to remove and 1 not upgraded.

That also failed, with:
```
schaller@hp-pavilion:~/proj/metasmoke/rubyonrails-intro/blog$ rails --version
Could not find rails-7.2.2, sprockets-rails-3.5.2, sqlite3-2.2.0-x86_64-linux-gnu, puma-6.4.3, importmap-rails-2.0.3, turbo-rails-2.0.11, stimulus-rails-1.3.4, jbuilder-2.13.0, bootsnap-1.18.4, debug-1.9.2, brakeman-6.2.2, rubocop-rails-omakase-1.0.0, web-console-4.2.1, capybara-3.40.0, selenium-webdriver-4.26.0, actioncable-7.2.2, actionmailbox-7.2.2, actionmailer-7.2.2, actionpack-7.2.2, actiontext-7.2.2, actionview-7.2.2, activejob-7.2.2, activemodel-7.2.2, activerecord-7.2.2, activestorage-7.2.2, activesupport-7.2.2, railties-7.2.2, sprockets-4.2.1, nio4r-2.7.4, msgpack-1.7.3, irb-1.14.1, reline-0.5.10, racc-1.8.1, rubocop-1.68.0, rubocop-minitest-0.36.0, rubocop-performance-1.22.1, rubocop-rails-2.27.0, addressable-2.8.7, nokogiri-1.16.7-x86_64-linux, rack-3.1.8, rack-test-2.1.0, regexp_parser-2.9.2, base64-0.2.0, logger-1.6.1, rexml-3.3.9, websocket-1.2.11, websocket-driver-0.7.6, zeitwerk-2.7.1, rails-dom-testing-2.2.0, rack-session-2.0.0, rails-html-sanitizer-1.6.0, useragent-0.16.10, builder-3.3.0, erubi-1.13.0, timeout-0.4.1, marcel-1.0.4, benchmark-0.3.0, bigdecimal-3.1.8, concurrent-ruby-1.3.4, connection_pool-2.4.1, drb-2.2.1, i18n-1.14.6, minitest-5.25.1, securerandom-0.3.1, rackup-2.2.0, rake-13.2.1, thor-1.3.2, rdoc-6.7.0, io-console-0.7.2, json-2.7.5, language_server-protocol-3.17.0.3, parallel-1.26.3, parser-3.3.5.1, rainbow-3.1.1, rubocop-ast-1.33.1, ruby-progressbar-1.13.0, unicode-display_width-2.6.0, public_suffix-6.0.1, net-imap-0.5.0, net-smtp-0.5.0, loofah-2.23.1, psych-5.1.2, ast-2.4.2, date-3.4.0, net-protocol-0.2.2, crass-1.0.6, stringio-3.1.1 in locally installed gems
Run `bundle install --gemfile /home/schaller/proj/metasmoke/rubyonrails-intro/blog/Gemfile` to install missing gems.
```

Restarting with https://gorails.com/setup/ubuntu/24.04

sudo apt-get update
sudo apt install build-essential rustc libssl-dev libyaml-dev zlib1g-dev libgmp-dev

curl https://mise.run | sh
echo 'eval "$(~/.local/bin/mise activate)"' >> ~/.bashrc
source ~/.bashrc

mise use --global ruby@3


ruby --version
#=> 3.3.5


gem update --system


gem install rails -v 8.0.0.rc2


rails -v
# Rails 8.0.0.rc2


## skipping the above; trying metasmoke's included Dockerfile:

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


Guides: https://guides.rubyonrails.org/


Rails:

The Rails philosophy includes two major guiding principles:

1. Don't Repeat Yourself: DRY is a principle of software development which states that "Every piece of knowledge must have a single, unambiguous, authoritative representation within a system". By not writing the same information over and over again, our code is more maintainable, more extensible, and less buggy.
2. Convention Over Configuration: Rails has opinions about the best way to do many things in a web application, and defaults to this set of conventions, rather than require that you specify minutiae through endless configuration files.