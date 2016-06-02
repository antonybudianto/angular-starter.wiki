### Clone or download the starter?
Simple. 
Download is for general purpose use.
Clone is only for collaborators since they need `.git` history.

Download from [releases](https://github.com/antonybudianto/angular2-starter/releases) page is highly recommended.

### Is it production ready?
The starter is ready for production bundling using either SystemJS or Webpack, but Angular 2 is still in **RC** phase, thus any unexpected changes may occur. I'm recommending to use it for production when it's stable. 

### Module `lodash` or else not found
Try to run `typings install` and try to compile again, don't forget to check the module usage/exports.
Most likely you run `npm install` with `--ignore-scripts` argument, that's why it's skipped.

### Duplicate identifier when compiling TypeScript file
Try to remove `/typings` folder and run `typings install`, this happens when running typings install twice or more.

### Adding new JS libraries like lodash, etc from npm
- Just do `npm install --save <package-name>`
- Look for the package typings and do `typings install <package-name> --save`, 
  if it's global one, add `--global`
- Then just import the package in your TypeScript file
```typescript
// example
import {filter} from 'lodash';
```
- and add the name in this [config file](https://github.com/antonybudianto/angular2-starter/blob/master/src/systemjs.conf.js), and the rest will be handled by SystemJS and its builder