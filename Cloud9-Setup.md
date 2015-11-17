1. Link to your github account
2. Clone from ChaoticNoise/gignado
3. Create file in workspace: .ruby-env
```
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```
4. Create file in workspace: .ruby-version
```
ruby-2.2.3
```
5. ``sudo vi /etc/apt/sources.list.d/pgdg.list``
```
deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main
```
6. ``wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -``
7. ``sudo apt-get update``

8. ``sudo apt-get install colordiff``
9. ``sudo apt-get install postgresql-9.4``
10. ``gem install bundler``
11. ``bundle install``
12. ``rake db:setup``

