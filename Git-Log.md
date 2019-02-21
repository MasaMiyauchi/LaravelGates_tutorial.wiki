# git log

ubuntu@la01:/var/www/2019_0103/MultiAuth$ git init
Initialized empty Git repository in /var/www/2019_0103/MultiAuth/.git/
ubuntu@la01:/var/www/2019_0103/MultiAuth$ git status
On branch master

No commits yet

Untracked files:
(use "git add ..." to include in what will be committed)

```
    .editorconfig
    .env.example
    .gitattributes
    .gitignore
    app/
    artisan
    bootstrap/
    composer.json
    composer.lock
    config/
    database/
    package.json
    phpunit.xml
    public/
    readme.md
    resources/
    routes/
    server.php
    storage/
    tests/
    webpack.mix.js
```
nothing added to commit but untracked files present (use "git add" to track)
ubuntu@la01:/var/www/2019_0103/MultiAuth$ git add -A
ubuntu@la01:/var/www/2019_0103/MultiAuth$ git status
On branch master

No commits yet

Changes to be committed:
(use "git rm --cached ..." to unstage)

```
    new file:   .editorconfig
    new file:   .env.example
    new file:   .gitattributes
    new file:   .gitignore
    new file:   app/Console/Kernel.php
    new file:   app/Exceptions/Handler.php
    new file:   app/Http/Controllers/Auth/ForgotPasswordController.php
    new file:   app/Http/Controllers/Auth/LoginController.php
    new file:   app/Http/Controllers/Auth/RegisterController.php
    new file:   app/Http/Controllers/Auth/ResetPasswordController.php
    new file:   app/Http/Controllers/Auth/VerificationController.php
    new file:   app/Http/Controllers/Controller.php
    new file:   app/Http/Kernel.php
    new file:   app/Http/Middleware/Authenticate.php
    new file:   app/Http/Middleware/CheckForMaintenanceMode.php
    new file:   app/Http/Middleware/EncryptCookies.php
    new file:   app/Http/Middleware/RedirectIfAuthenticated.php
    new file:   app/Http/Middleware/TrimStrings.php
    new file:   app/Http/Middleware/TrustProxies.php
    new file:   app/Http/Middleware/VerifyCsrfToken.php
    new file:   app/Providers/AppServiceProvider.php
    new file:   app/Providers/AuthServiceProvider.php
    new file:   app/Providers/BroadcastServiceProvider.php
    new file:   app/Providers/EventServiceProvider.php
    new file:   app/Providers/RouteServiceProvider.php
    new file:   app/User.php
    new file:   artisan
    new file:   bootstrap/app.php
    new file:   bootstrap/cache/.gitignore
    new file:   composer.json
    new file:   composer.lock
    new file:   config/app.php
    new file:   config/auth.php
    new file:   config/broadcasting.php
    new file:   config/cache.php
    new file:   config/database.php
    new file:   config/filesystems.php
    new file:   config/hashing.php
    new file:   config/logging.php
    new file:   config/mail.php
    new file:   config/queue.php
    new file:   config/services.php
    new file:   config/session.php
    new file:   config/view.php
    new file:   database/.gitignore
    new file:   database/factories/UserFactory.php
    new file:   database/migrations/2014_10_12_000000_create_users_table.php
    new file:   database/migrations/2014_10_12_100000_create_password_resets_table.php
    new file:   database/seeds/DatabaseSeeder.php
    new file:   package.json
    new file:   phpunit.xml
    new file:   public/.htaccess
    new file:   public/css/app.css
    new file:   public/favicon.ico
    new file:   public/index.php
    new file:   public/js/app.js
    new file:   public/robots.txt
    new file:   public/svg/403.svg
    new file:   public/svg/404.svg
    new file:   public/svg/500.svg
    new file:   public/svg/503.svg
    new file:   public/web.config
    new file:   readme.md
    new file:   resources/js/app.js
    new file:   resources/js/bootstrap.js
    new file:   resources/js/components/ExampleComponent.vue
    new file:   resources/lang/en/auth.php
    new file:   resources/lang/en/pagination.php
    new file:   resources/lang/en/passwords.php
    new file:   resources/lang/en/validation.php
    new file:   resources/sass/_variables.scss
    new file:   resources/sass/app.scss
    new file:   resources/views/welcome.blade.php
    new file:   routes/api.php
    new file:   routes/channels.php
    new file:   routes/console.php
    new file:   routes/web.php
    new file:   server.php
    new file:   storage/app/.gitignore
    new file:   storage/app/public/.gitignore
    new file:   storage/framework/.gitignore
    new file:   storage/framework/cache/.gitignore
    new file:   storage/framework/cache/data/.gitignore
    new file:   storage/framework/sessions/.gitignore
    new file:   storage/framework/testing/.gitignore
    new file:   storage/framework/views/.gitignore
    new file:   storage/logs/.gitignore
    new file:   tests/CreatesApplication.php
    new file:   tests/Feature/ExampleTest.php
    new file:   tests/TestCase.php
    new file:   tests/Unit/ExampleTest.php
    new file:   webpack.mix.js
```
ubuntu@la01:/var/www/2019_0103/MultiAuth$ git commit -m "first commit/add all file"
[master (root-commit) [ed41e71](https://github.com/MasaMiyauchi/LaravelGates_tutorial/commit/ed41e71528490a6073a814ffaacdf4da092e93f9)] first commit/add all file
92 files changed, 8299 insertions(+)
create mode 100644 .editorconfig
create mode 100644 .env.example
create mode 100644 .gitattributes
create mode 100644 .gitignore
create mode 100644 app/Console/Kernel.php
create mode 100644 app/Exceptions/Handler.php
create mode 100644 app/Http/Controllers/Auth/ForgotPasswordController.php
create mode 100644 app/Http/Controllers/Auth/LoginController.php
create mode 100644 app/Http/Controllers/Auth/RegisterController.php
create mode 100644 app/Http/Controllers/Auth/ResetPasswordController.php
create mode 100644 app/Http/Controllers/Auth/VerificationController.php
create mode 100644 app/Http/Controllers/Controller.php
create mode 100644 app/Http/Kernel.php
create mode 100644 app/Http/Middleware/Authenticate.php
create mode 100644 app/Http/Middleware/CheckForMaintenanceMode.php
create mode 100644 app/Http/Middleware/EncryptCookies.php
create mode 100644 app/Http/Middleware/RedirectIfAuthenticated.php
create mode 100644 app/Http/Middleware/TrimStrings.php
create mode 100644 app/Http/Middleware/TrustProxies.php
create mode 100644 app/Http/Middleware/VerifyCsrfToken.php
create mode 100644 app/Providers/AppServiceProvider.php
create mode 100644 app/Providers/AuthServiceProvider.php
create mode 100644 app/Providers/BroadcastServiceProvider.php
create mode 100644 app/Providers/EventServiceProvider.php
create mode 100644 app/Providers/RouteServiceProvider.php
create mode 100644 app/User.php
create mode 100755 artisan
create mode 100644 bootstrap/app.php
create mode 100644 bootstrap/cache/.gitignore
create mode 100644 composer.json
create mode 100644 composer.lock
create mode 100644 config/app.php
create mode 100644 config/auth.php
create mode 100644 config/broadcasting.php
create mode 100644 config/cache.php
create mode 100644 config/database.php
create mode 100644 config/filesystems.php
create mode 100644 config/hashing.php
create mode 100644 config/logging.php
create mode 100644 config/mail.php
create mode 100644 config/queue.php
create mode 100644 config/services.php
create mode 100644 config/session.php
create mode 100644 config/view.php
create mode 100644 database/.gitignore
create mode 100644 database/factories/UserFactory.php
create mode 100644 database/migrations/2014_10_12_000000_create_users_table.php
create mode 100644 database/migrations/2014_10_12_100000_create_password_resets_table.php
create mode 100644 database/seeds/DatabaseSeeder.php
create mode 100644 package.json
create mode 100644 phpunit.xml
create mode 100644 public/.htaccess
create mode 100644 public/css/app.css
create mode 100644 public/favicon.ico
create mode 100644 public/index.php
create mode 100644 public/js/app.js
create mode 100644 public/robots.txt
create mode 100644 public/svg/403.svg
create mode 100644 public/svg/404.svg
create mode 100644 public/svg/500.svg
create mode 100644 public/svg/503.svg
create mode 100644 public/web.config
create mode 100644 readme.md
create mode 100644 resources/js/app.js
create mode 100644 resources/js/bootstrap.js
create mode 100644 resources/js/components/ExampleComponent.vue
create mode 100644 resources/lang/en/auth.php
create mode 100644 resources/lang/en/pagination.php
create mode 100644 resources/lang/en/passwords.php
create mode 100644 resources/lang/en/validation.php
create mode 100644 resources/sass/_variables.scss
create mode 100644 resources/sass/app.scss
create mode 100644 resources/views/welcome.blade.php
create mode 100644 routes/api.php
create mode 100644 routes/channels.php
create mode 100644 routes/console.php
create mode 100644 routes/web.php
create mode 100644 server.php
create mode 100644 storage/app/.gitignore
create mode 100644 storage/app/public/.gitignore
create mode 100644 storage/framework/.gitignore
create mode 100644 storage/framework/cache/.gitignore
create mode 100644 storage/framework/cache/data/.gitignore
create mode 100644 storage/framework/sessions/.gitignore
create mode 100644 storage/framework/testing/.gitignore
create mode 100644 storage/framework/views/.gitignore
create mode 100644 storage/logs/.gitignore
create mode 100644 tests/CreatesApplication.php
create mode 100644 tests/Feature/ExampleTest.php
create mode 100644 tests/TestCase.php
create mode 100644 tests/Unit/ExampleTest.php
create mode 100644 webpack.mix.js
ubuntu@la01:/var/www/2019_0103/MultiAuth$ git push --set-upstream [git@github.com](mailto:git@github.com):MasaMiyauchi/LaravelGates_tutorial.git master
Counting objects: 122, done.
Compressing objects: 100% (104/104), done.
Writing objects: 100% (122/122), 196.85 KiB | 2.12 MiB/s, done.
Total 122 (delta 9), reused 0 (delta 0)
remote: Resolving deltas: 100% (9/9), done.
To github.com:MasaMiyauchi/LaravelGates_tutorial.git

 [new branch]      master -> master
  Branch 'master' set up to track remote branch 'master' from '[git@github.com](mailto:git@github.com):MasaMiyauchi/LaravelGates_tutorial.git'.
  ubuntu@la01:/var/www/2019_0103/MultiAuth$