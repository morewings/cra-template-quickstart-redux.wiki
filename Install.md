# Install

```sh
npx create-react-app %PROJECT_NAME% --template quickstart-redux
```
or

```shell
yarn create react-app %PROJECT_NAME% --template quickstart-redux
```

`npx` command installs the most recent stable version of CRA from NPM. `--template` parameter points to this template, note that `cra-template-` prefix is omitted.

Then

```shell
cd %PROJECT_NAME%
yarn start # runs prepare.js and runs development server
```