# Folder structure

## `/` or `root`
The root of this starter contains many configuration files and have the main `index.html` file.   
- Karma files
  - `karma.conf.js`
  - `karma-test-shim.js` (Credits to Julie Ralph for her [ng2-test-seed](https://github.com/juliemr/ng2-test-seed), I modified it to suit Angular 2 Beta and spec file regex)
- Gulp files
  - `gulpfile.js`
  - `gulp.config.js`
- TS files
  - `tsconfig.json`
- Other files
  - `bower.json`
  - `package.json`
  - `.travis.yml`
  - `LICENSE`
  - `README.md`

## `/app`
This folder contains all your Angular 2 application file, like component, directive, pipe, service, bootstrap, css, and other application related files.   
You also store your unit test file (*.spec.ts) in this folder, it's up to you whether you want to store it side-by-side or inside `/app/test` folder as long as:
- It's inside `/app` folder
- Have `.spec.ts` extension

## `/tasks`
This folder contains all gulp task files, here are the included task files:
- `build.js`
- `clean.js`
- `serve.js`
- `test.js`
- `typescript.js`   

The file name reflects to its purpose. You can also add new task file in this folder and you can use it right away.

## `/test-helpers`
This folder can be used to store test-related helper file like:
- Custom matcher for [Jasmine](http://jasmine.github.io/)
- Mock-data files
- Other test related helpers

> Store the file with `*.ts` extension, and you can also store it within a folder too 
> example: `/test-helpers/mock-data/user.ts`