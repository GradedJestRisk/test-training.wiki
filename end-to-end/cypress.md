# Cypress

## Install

Steps:
* install module and binary (used by browser)` npm install cypress --save-dev `
* check 
```
npx cypress --version
```
* you should get 2 items
 ```
Cypress package version: ...
Cypress binary version: ....
```
* launch IDE <code>npx cypress open</code>
* launch action test sample
* check you can access intermediate steps

## Run

List:
* no GUI at all : `npx cypress run --headless`
* test from folder: `npx cypress run --spec "**/<FOLDER>/*.feature"`

## Native

get
https://docs.cypress.io/api/commands/get

```shell
cy.get('a[aria-current="page"]').should("be.visible");
```


## Testing-library

You can use DOM testing library in Cypress


### Install

https://github.com/testing-library/cypress-testing-library
```shell
npm install @testing-library/cypress
```

### Roles

https://testing-library.com/docs/queries/byrole/

List of roles
- 
- `combobox` fro drop-down list

https://www.w3.org/TR/html-aria/#docconformance


### Select

#### get
To get exactly one element and fail if zero or more than one

#### find
To search, return a collection (even empty)


### Assert

https://docs.cypress.io/guides/references/assertions

Simple
```shell
```shell
cy.get($SELECTOR).should("be.visible");
```
```

### Act

https://www.browserstack.com/guide/handle-dropdown-in-cypress

## Lint

no `.only()`

https://www.npmjs.com/package/eslint-plugin-no-only-tests