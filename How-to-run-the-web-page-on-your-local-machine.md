Install the prerequisites (on Ubuntu):
* `sudo apt-get install ruby ruby-dev make gcc nodejs`
* `sudo gem install jekyll --no-rdoc --no-ri`
* `sudo gem install bundler --no-rdoc --no-ri`

Checkout the branch that contains the web pages:
* `git checkout gh-pages`

Install the dependencies of the web page project:
* `bundle install`

Note that you need to change the base href from `<base href="/jsonforms/">` to `<base href="/">` in the `index.html` and in the `common/main_menu.html` before running the web page locally.

Locally run the web page project:
* `bundle exec jekyll serve`