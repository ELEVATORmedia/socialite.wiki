# Managing Github Package Releases for `French-Press`

## How it works
When looking at the current structure of the `French-Press` project structure, you will see the following:
```
.
├── src
├── test
├── .eslintrc
├── .gitignore
├── .npmignore
├── .npmrc
├── .prettierrc.js
├── package.json
├── README.md
└── yarn.lock
```
Files of importance here that relate to the management of GitHub Packages deployment are
* `.npmignore` - 
* `.npmrc` - 
* `package.json` - 

As  `.npmrc` implies, you can also have a personal `nprmc` file stored for your global user in the `~/.npmrc` folder for your user. 

> If you are on MacOS, the file may be hidden from your system and can be seen in the Finder app by tapping `⌘ + SHIFT + .`

The `.npmrc` stores a *personal access token* unique to your GitHub user and is used to authenticate with Github’s servers so the package can be published appropriately. 

## Setting up a new Access Token
If you need to create an access token for your user, you can do so by navigating to our Developer settings `Personal Access Tokens` page ([Click here for direct access](https://github.com/settings/tokens))

Note that each token is only created once, and cannot be shared between users. In addition to this, each access token is given a specific **scope** of permissions such that its main purpose is well known. 

> IMPORTANT: Once you have generated an access token, you must save it in a secure location, as you will **not** be able to access it directly from Github again.


Once you have your token, you can be authenticated via the NPM CLI in two ways: By editing your `~/.npmrc` file directly, or by logging into your npm publishing account with your new credentials:

```bash
npm login --registry=https://npm.pkg.github.com
```
