As a developer who works with many environments, like local machine, your friend's machine, staging, QA, or production, each environment have their own specific settings and you don't want the settings to be commited to source control and breaks other environments.

The starter supports file-based and strong-typed environment variables

### ❔ How it works
It works by reading your `env.json` located at project root and transforming it into a TypeScript file that exports a **const** so you can import it into your application.

### ℹ️ How to use
1. Define your app env interface in `src/app/shared/constant/env.model.ts`
   - The key can be optional
   - The key types must be **valid JSON data types**
2. Create `env.json` file at project root and add your env key-value pairs there.
   - The key must matches the env interface defined in step 1, *unless* it's an optional key
3. Now, every transpilation will generate a new `src/app/shared/constant/env.ts` and
   you can import it to your application, or you can run it manually by running `npm run env`

### 💡 Tips
- You can directly change `src/app/shared/constant/env.ts` file for fast update and response in development
- Store the production version of `env.json` on server and copy it to the project root before `npm run build`
- Both `env.json` and `src/app/shared/constant/env.ts` are git-ignored so changing them won't affect other environments.

### ⚠️ Warning
- Since this is **client-side** environment variables, **DON'T STORE** SENSITIVE INFORMATION like your api tokens, secret keys, or other variables that should be kept secret on **server-side**