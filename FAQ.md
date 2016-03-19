### Duplicate identifier when compiling TypeScript file
Try to remove `/typings` folder and run `typings install`, this happens when running typings install twice or more.

### Adding new JS libraries like lodash, etc from npm
Just do `npm install --save <package-name>` and add the name in this [config file](https://github.com/antonybudianto/angular2-starter/blob/master/systemjs.conf.js#L6), and the rest will be handled by SystemJS and its builder