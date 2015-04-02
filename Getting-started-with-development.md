# Getting started with local development

* Clone the repo: `git clone https://github.com/jayroh/thredded.git`
* The most active branch right now is `jro-base-theme`. Check that branch out first.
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

* At this point everything is ready to run. The following will spin up a server against the dummy app in `spec/dummy`

  ```sh
  rake dev
  ```