# Welcome to Angular 2 Starter Wiki!
## Overview
This starter contains almost everything you need to start developing [Angular 2](https://angular.io/): 
* [TypeScript](http://www.typescriptlang.org/) for the base language
* [Gulp](http://gulpjs.com/) for workflow (from *serve*, *watch*, *compile*, *test* to *build*)
* [Bower](http://bower.io/) for front-end package manager
* [NPM](https://www.npmjs.com/) for angular2 & dev-tooling package manager
* [Live Server](https://github.com/tapio/live-server) for development server & reload capability
* [SystemJS](https://github.com/systemjs/systemjs) for module loader
* [Karma](http://karma-runner.github.io/) for test-runner
* [Jasmine](http://jasmine.github.io/) for test framework
* [Istanbul](https://github.com/gotwarlost/istanbul) for test coverage
  * with [Remap Istanbul](https://github.com/SitePen/remap-istanbul) for remapping Javascript to TypeScript coverage
* [SystemJS Builder](https://github.com/systemjs/builder) for module bundling in production

## Simple Workflow
### Getting started... 
You may **start** by running `gulp` (default to `gulp serve-dev`) and it'll start the local server and popup a browser and you're basically ready for development!    
   There will be 2 watches at this time:
   * TypeScript (compile changed `*.ts` file, then reload)
   * SASS (compile changed `*.scss` file, then reload)   

Whatever file you change, the browser will reload automatically! :+1: 

### Let's commit, but... many compiled files!
As you code, you may want to **commit** your work to VCS, and you need to clean up the compiled files before that.   
Just run `gulp clean` and you're ready to commit your work :smile: 

### I want to add front-end libraries...
Sometimes you may want to **add** another **front-end libraries**, just run `bower install <package-name>` like usual and update your `index.html` assets reference by running `gulp wiredep`.   
Done, no need to add `<link href=..` or `<script src=..` references manually! :cool: 

### Testing...
Now you want to do unit **testing**, just create the spec file within `/app` folder with `*.spec.ts` format.   
   You may want to create a mock data or Jasmine custom matcher, create the file in `/test-helpers` folder with    `*.ts` format.   
   Run your test with `gulp test` and enjoy the coverage in TypeScript inside `/report` folder. :smile: 
   
### I'm ready for production! (finally... :sob: )
Ready for **production**? Just run `gulp build` and it'll run your test, if it passed, it'll continue to create the bundle, you can see the result in `/build` folder.   
You can also serve the build by running `gulp serve-build` and in a moment, you can enjoy your build result in your browser! :tada:  

### Coverage
You may want to update your **coverage** with [Coveralls.io](https://coveralls.io/) and you will need the `lcov.info` file. Don't worry, it's already generated inside `/report/remap` folder :sunglasses: 