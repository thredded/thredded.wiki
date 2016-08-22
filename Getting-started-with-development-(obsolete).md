* Clone the repo: `git clone https://github.com/jayroh/thredded.git`
* The most active branch right now is `v0.1.0`. Create feature branches, and rebase often, off of that branch.
* If you don't want test against, or use, mysql (or postgresql for that matter) - comment out the mysql2 (or postgres) requirement in `thredded.gemspec`

  ```ruby
  # s.add_development_dependency 'mysql2'
  ```

* Install dependencies: `cd thredded && bundle install`
* Create and migrate the databases:

  ```sh
  rake db:create db:migrate
  RAILS_ENV=test rake db:create db:migrate
  ```
* Seed the database so you have some data to play with:
  
  ```sh
  rake dev:seed
  ```
* At this point everything is ready to run. The following will spin up a server against the dummy app in `spec/dummy`

  ```sh
  rake dev:server
  ```

### URLs of Interest

* http://localhost:9292/sessions/new - sign in w/just a name.
* http://localhost:9292/thredded/ - the root of the engine, the main messageboard listing. You can drill down into each messageboard, topic and posts index starting here.
* http://localhost:9292/thredded/theme - the theme "style-guide" that aggregates a whole lot of views, partials and style components.

### File Locations of Interest

* `spec/dummy/app/themes/default` - the one theme so far, "default".
* `spec/dummy/app/themes/default/assets` - all css, js (es6), images, etc go here
* `spec/dummy/app/themes/default/views/thredded` - the views for the thredded engine. Note that these are namespaced within `thredded` per the usual rails engine conventions.
* `spec/dummy/app/themes/default/views/layouts` - the ... layouts.