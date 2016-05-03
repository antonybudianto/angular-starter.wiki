## Getting started... 
You may **start** by running `gulp` (default to `gulp serve-dev`). It'll start the local web server, popup a browser and you're ready for development!    
   There will be 2 watches at this time:
   * TypeScript (compile changed `*.ts` file, then reload)
   * SASS (compile changed `*.scss` file, then reload)   

Whatever file you change, the browser will reload automatically! :+1: 

## Let's commit, but... many compiled files!
As you code, you may want to **commit** your work to VCS, and you need to clean up the compiled files before that.   
Just run `gulp clean` and you're ready to commit your work :smile: 
> Now compiled files are `git-ignored`, but make sure to clean too

## I want to add front-end packages...
Now all front-end packages should be installed using [npm](https://www.npmjs.com/)
### JavaScript/TypeScript packages
- Follow this [instruction](https://github.com/antonybudianto/angular2-starter/wiki/FAQ/_edit#adding-new-js-libraries-like-lodash-etc-from-npm)

### CSS packages
- You can include the link references in `index.html` within `app:css` tag
```html
<!-- app:css -->
<link rel="stylesheet" href="node_modules/.../main.css">
<!-- endinject -->
```

### SASS packages
- You can `@import` them in `assets/styles/main.scss`

## Testing...
Now you want to do unit **testing**, just create the spec file within `/app` folder with `*.spec.ts` format.   
   You may want to create a mock data or Jasmine custom matcher, create the file in `/test-helpers` folder with    `*.ts` format.   
   Run your test with `gulp test` and enjoy the coverage in TypeScript inside `/report` folder. :smile: 
   
## I'm ready for production! (finally... :sob: )
Ready for **production**? Just run `gulp build` and it'll run your test, if it passed, it'll continue to create the bundle, you can see the result in `/build` folder.   
You can also serve the build by running `gulp serve-build` and in a moment, you can enjoy your build result in your browser! :tada:  

## Coverage
You may want to update your **coverage** with [Coveralls.io](https://coveralls.io/) and you will need the `lcov.info` file. Don't worry, it's already generated inside `/report/remap` folder :sunglasses: 