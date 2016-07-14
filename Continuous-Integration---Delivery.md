The starter supports Continuous integration and delivery pipeline by:
- Installing only needed dependencies so it's faster and efficient
- Run linting and unit test and will fail the build if one test failed
- Build the production ready artifact

## Getting started
1. Install global gulp CLI (only once)

   ```bash
   npm i -g gulp
   ```
2. Clone your project repository and change directory to there
3. Install packages needed for production build
   ```bash
   npm install --production
   ``` 

4. Finally run the build tasks
   ```bash
   gulp build
   ```
   It will run unit tests and if all passed, it will create the report and the artifact

5. Now you can get the artifact in `build` folder and process it further (scan, delivery, deploy and etc.)


> You don't need `--production` when `NODE_ENV` set to `production`

___


## Recommendation
- Adjust your dependencies according to your project needs, so it can boost install time during build process
  - Moves all packages used only during development to `devDependencies`
- Use [gzip extension](https://github.com/ngstarter/gzip-extension) to compress your static assets