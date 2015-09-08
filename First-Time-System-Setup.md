To use [React](http://facebook.github.io/react/) and [Carbon](https://github.com/sage/carbon) with your local environment, you will need the following installed:

* [Node.js](https://nodejs.org/)
* [Gulp.js](http://gulpjs.com/)
* [Carbon CLI](https://github.com/sage/carbon-factory)

## Installing Node.js

* Download and install the Node package from [https://nodejs.org/](https://nodejs.org/). This will also install npm.
* *Optional:* If you are getting permission issues when you install modules using npm, you may need to change the permission of your npm directory. Follow the instructions on [npm's website](https://docs.npmjs.com/getting-started/fixing-npm-permissions), we have also found that running the following can resolve the issue:

```bash
sudo chown -R $(whoami) ~/.npm
```

## Installing Gulp.js

* You should be able to install [Gulp.js](http://gulpjs.com/) using npm:

```bash
npm install --g gulp
```

## Installing Carbon CLI

* You should be able to install [Carbon CLI](https://github.com/sage/carbon-factory) using npm:

```bash
npm install --g sage/carbon-factory
```