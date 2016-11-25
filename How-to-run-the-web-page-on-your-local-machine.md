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

  * `npm run gen-md`

6. Finally, start the webpage by entering:

  * `npm run start`

In order to release the website, that is, pushing the build result of the `dist` folder to the `gh-pages` branch, follow these steps (this process is not yet ideal as the `dist` folder is also versioned; this will be improved in the future). 

**NOTE**: these commands are exeucted from the upstream repository.

* Run `npm run build` if haven't already done so
* Stage your changes. Also add the `dist` folder to the commit
* Now push your changes to the `website` branch
* Release your changes to the `gh-pages` branch 
  (**ATTENTION**: you need to execute this command from the root directory) of : 
  ```git push origin `git subtree split --prefix dist website`:gh-pages --force```


