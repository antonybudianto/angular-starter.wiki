Now I've migrated this starter into Webpack, you can find it [here](https://github.com/antonybudianto/angular-webpack-starter). It's on Beta stage and working good, will be finalized soon!

### Beginning
The reason why I decided to move:
- SystemJS configuration is too complicated
  - example: new package needs to be configured and added to Karma serve list, no config at all using Webpack :smile: 
- SystemJS is not stable
- Webpack can integrate AoT, lazy loading, and tree shaking at once seamlessly
- Angular CLI used and published `@ngtools/webpack` where we can use with Webpack

SystemJS is not entirely bad since its reload time is faster than Webpack (even with HMR), but Webpack may bring more features and stability.

### Moving forward
You can start migrating your app by copying the `src` folder into the new repo clone, then adjust your dependencies.

I'll still accepting pull requests, but may not looking into issues anymore.

If you prefer to stay, feel free to fork and maintain it.

Thank you.
- Antony