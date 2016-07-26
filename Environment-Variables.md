The starter supports file-based environment variables

### ℹ️ How to use
1. Define your app env interface in `src/app/shared/constant/env.model.ts`
   - The key can be optional
   - The key types must be **valid JSON data types**
2. Create `env.json` file at project root and add your env key-value pairs there.
3. Now, every transpilation will generate a new `src/app/shared/constant/env.ts` and
   you can import it to your application

### 💡 Tips
- You can directly change `src/app/shared/constant/env.ts` file for fast update and response in development
- Store the production version of `env.json` and copy it to the project root before `npm run build`

> Both `env.json` and `src/app/shared/constant/env.ts` are git-ignored so changing them won't affect other environments.