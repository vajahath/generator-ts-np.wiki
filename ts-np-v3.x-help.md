For introduction and usage of the generator see [generator/READEME.md](https://github.com/vajahath/generator-ts-np/tree/master/generator).

For contributing guidelines, see this [READEME.md](https://github.com/vajahath/generator-ts-np)

## Some questions generator will ask

```
? What is your npm package name? (without @scope) test
? What is your npm scope?  (without @) (If you want to publish at global scope, leave this field empty(or empty string ''). It is always nice to publish packages under a scope. Learn more about scopes here: https://docs.npmjs.com/misc/scope) myscope
? What is your Github username? (This will be your GitHub scope, if you want to publish this package to GitHub Package Registry) myname
? The Github repository name? newpackage
? Package description? (this will appear on package.json and README) description
? The compatible node versions spec (defaults to every versions >= 8) >=8
? Full name of package owner?(for setting up README and package.json) My Good Name
? Email of the owner? (for setting package.json) test@ezam
? Licence year? (defaults to current year) 2019
? What is your Twitter username? (for scaffolding README) sdf
```
- **Your npm scope:**
Your package will be published under this scope. So you can install it like `npm install @scope/your-package`. Learn more about scopes [here](https://docs.npmjs.com/misc/scope).

- **Your GitHub scope:**
Mostly this is your GitHub username. So you can publish this package to [GitHub Package Registry](https://github.com/features/packages) later. [See how to configure it](---). You can publish the same package to npm and GitHub at the same time. But remember to be consistent. That is why this generator 💝.

- **Compatible node versions spec:**
Defines which version of node can run your package.

## Some npm scripts and their uses

**Featured command 🌟 `npm test`**: It is the right combination of all other commands.

You don't usually want to use the following scripts directly. But if you need, you can. (These are actually consumed by the other scripts like `npm run build` or `test`)

- **npm run src-build:**
Build source files in `/src` and produces `/dist`.

- **npm run tests-build:**
Build test files `/tests` and produces `/tests-dist`.

- **npm run rescope:**
Used for automated deployment by GitHub Actions. Uses [npm-scope-prefixer](https://www.npmjs.com/package/@vaju/npm-scope-prefixer).

- **npm run copy-assets:**
For copying non `.ts` files to necessary places. Uses Gulp.

- **npm run clean-builds:**
For clearing build directory for a fresh build.

## Automated Build 🧪 and Deployment ✅

### Build

* Rename `.github/workflows/Build.yml_disabled` to `.github/workflows/Build.yml`
* Edit the file if required
* Commit and push

### Deploy

* Rename `.github/workflows/Deploy.yml_disabled` to `.github/workflows/Deploy.yml`
* Edit the file if required
* Go to your **repository** settings and add [GitHub token](https://github.com/settings/tokens) and [NPM tokens](https://docs.npmjs.com/creating-and-viewing-authentication-tokens) to your repository secrets. Note that these tokens must have publish rights.
* For releasing(deploying) a new version, go to releases and publish a new release. The deploy action will automatically start.
