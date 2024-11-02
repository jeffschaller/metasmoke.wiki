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

Guides: https://guides.rubyonrails.org/


Rails:

The Rails philosophy includes two major guiding principles:

1. Don't Repeat Yourself: DRY is a principle of software development which states that "Every piece of knowledge must have a single, unambiguous, authoritative representation within a system". By not writing the same information over and over again, our code is more maintainable, more extensible, and less buggy.
2. Convention Over Configuration: Rails has opinions about the best way to do many things in a web application, and defaults to this set of conventions, rather than require that you specify minutiae through endless configuration files.