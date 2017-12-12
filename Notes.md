# PART I

### What is Composer?

Composer is a tool for dependency management in PHP. It allows you to declare the libraries your project depends on and it will manage (install/update) them for you.

It helps us installing/updating various requirements/components for our app such as Laravel framework, Doctrine, lodash etc..

https://getcomposer.org/doc/00-intro.md
https://www.apachefriends.org/download.html

for composer properties in details we can review this link: https://getcomposer.org/doc/04-schema.md#require-dev

Composer 

### **Composer Install vs Composer Update**

**COMPOSER INSTALL**

composer install will not update anything; it will just install all the dependencies as specified in the _composer.lock_ file

In detail:

Check if composer.lock file exists (if not, run composer-update and create it)
Read composer.lock file
Install the packages specified in the composer.lock file

**COMPOSER UPDATE**

composer update will update your depencencies as they are specified in composer.json

For example, if you require this package as a dependency:

"mockery/mockery": "0.9.*",
and you have actually installed the 0.9.1 version of the package, running composer update will cause an upgrade of this package (for example to 0.9.2, if it's already been released)

in detail composer update will:

Read composer.json
Remove installed packages that are no more required in composer.json
Check the availability of the latest versions of your required packages
Install the latest versions of your packages
Update composer.lock to store the installed packages version

**When to install and when to update**

composer update is mostly used in the 'development phase', to upgrade our project packages according to what we have specified in the composer.json file,
composer install is primarily used in the 'deploying phase' to install our application on a production server or on a testing environment, using the same dependencies stored in the composer.lock file created by composer update.

For more understanding let's have an hands on example.

Let's have larvel Install first: run laravel new nameofproject

then run composer Install

Let's use the package https://github.com/barryvdh/laravel-debugbar as example.

add this to require section of composer.json:

"barryvdh/laravel-debugbar": "*"

tip: composer show - to show all installed packages.

then run composer install again

**see hands on example

then run composer update

**see hands on example

change added package to.

"barryvdh/laravel-debugbar": "2.4.3"

tip: We should avoid using * for versions.
tip: we can also use composer require new/package ~2.5

**Using --no-dev**

** see hands on example

** Using --optimize-autoloader**

** see hands on example

# PART II

### What is NPM?

npm is a package manager for the JavaScript programming/scripting language. It is the default package manager for the JavaScript runtime environment Node.js

basically npm makes it easy for JavaScript developers to share and reuse code, and it makes it easy to update the code that you're sharing.

Node Js Installation: https://nodejs.org/en/download/
Once Installed, run _npm init_
Input name then just enter all the way.
then run npm install

Tip: npm list - to show all installed packages.

### **NPM Install vs NPM Update**

npm install installs all modules that are listed on package.json file and their dependencies.

npm update updates all packages in the node_modules directory and their dependencies

Let's have some hands on example.

for this we will use the package: https://www.npmjs.com/package/gulp

Installing gulp:
copy this to package.json

  "dependencies": {
    "gulp": "3.9.0"
  }

or just run 

npm install gulp@3.9.0

Some Options:
--save-dev is used to save the package for development purpose. Example: unit tests, minification. 
--save is used to save the package required for the application to run mostly packages that are needed for production.

npm install --production
**see hands on example

npm update
**see hands on example

--END--