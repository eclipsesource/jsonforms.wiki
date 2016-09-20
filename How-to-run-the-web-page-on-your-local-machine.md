1. Install the prerequisites (on Ubuntu):

  * `sudo apt-get install ruby ruby-dev make gcc nodejs zlib1g-dev`
  * `sudo gem install jekyll --no-rdoc --no-ri`
  * `sudo gem install bundler --no-rdoc --no-ri`

2. Checkout the branch that contains the web pages:

  * `git checkout website`

3. Install the dependencies of the web page project:

  * `bundle install`
  * `npm install`

4. Change the base href from `<base href="/jsonforms/">` to `<base href="/">` in the `src/index.html` and in the `partials/common/main_menu.html`.

5. Generate the HTML from the Markdown files that is referenced in the `app.js` file.

  * `bundle exec jekyll build --source partials/docs --destination _site/partials/docs/`

6. Finally, start the webpage by entering:

  * `npm run start`

In order to release the website, that is, pushing the build result of the `dist` folder to the `gh-pages` branch, execute the following command:

```git push origin `git subtree split --prefix dist website`:gh-pages```
