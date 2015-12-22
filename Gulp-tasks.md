## Gulp tasks
1. `gulp` or `gulp serve-dev`   
Serve the application in development mode
 - It'll auto-wire your bower dependencies to `index.html`
 - Compile all `*.ts` files
 - Start `live-server`, open up a browser, and watch for file changes
 - If `*.ts` file is changed, it'll recompile and refresh your browser.   

2. `gulp serve-build`   
Serve the application in production mode
 - It'll cleanup previous build folder
 - Compile all `*.ts`
 - Run SystemJS Builder to bundle the `app/boot.js` into `build/app/boot.js` and **uglify** it
 - Bundle all bower dependencies into one file and **minifyCss**/**uglify** it
 - Copy fonts in bower dependencies to build folder
 - Remove unused script reference since it's already bundled in `build/app/boot.js`
 - Copy all `*.html` in `app` folder, then start `live-server`.   

3. `gulp build-sjs`   
Create application production bundle, same as `gulp serve-build` but only create the bundle, no `live-server`

4. `gulp clean`   
Clean build folder

5. `gulp clean-compile`   
Clean all compiled TypeScript files `*.ts` such as `*.js` or `*.map`