### Create C9 Project
1. Link to your github account
2. Select Repositories from left side menu
2. Clone from ChaoticNoise/gignado
3. Choose Custom Workspace

### Install Ruby 2.2.3
1. ``rvm install ruby-2.2.3``
2. ``echo ruby-2.2.3 > .ruby-version``

### Setup RVM to load on terminal
1. ``vi ~/.bashrc``
2. Add the following line to the bottom of the .bashrc file:
    ```
    rvm in ~/workspace
    ```

### Install Gems
1. ``gem install bundler --no-rdoc --no-ri``
2. ``bundle install``

### Install Postgresql 9.4
1. ``sudo vi /etc/apt/sources.list.d/pgdg.list``
    ```
    deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main
    ```
2. ``wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -``
3. ``sudo apt-get update``
4. ``sudo apt-get install colordiff``
5. ``sudo apt-get remove postgresql-9.3``
6. ``sudo apt-get install postgresql-9.4``
7. ``sudo vi /etc/postgresql/9.4/main/postgresql.conf``
```
port=5432
```
8. ``sudo service postgresql restart``
9. ``sudo sudo -u postgres psql``
```
CREATE ROLE ubuntu SUPERUSER LOGIN;
UPDATE pg_database SET datistemplate = FALSE WHERE datname = 'template1';
DROP DATABASE template1;
CREATE DATABASE template1 WITH TEMPLATE = template0 ENCODING = 'UNICODE';
UPDATE pg_database SET datistemplate = TRUE WHERE datname = 'template1';
\c template1
VACUUM FREEZE;
\q
```
10. ``rake db:setup``

### Setup Google Authentication
1. <https://console.developers.google.com/apis/credentials>
2. Select Gignado Authentication
3. Note the Client ID & Secret Key
4. Add a new authorized redirect URL for C9: https://gignado-yourusername.c9users.io/members/auth/google_oauth2/callback
5. ``vi .ruby-env``
```
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

### Run Server
1. I've written a script you can run: bin/c9. This runs the following command
```
bundle exec rails s -p $PORT -b $IP
```
2. Ether click on the Preview button or Open your browser to your application:
<https://gignado-yourusername.c9users.io>


