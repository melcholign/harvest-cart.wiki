# Documentation Tool

A documentation tool / generator is a programming tool which produces software documentation for the API (its modules, classes, functions, variables, etc.) or end-user guides, so that programmers or end-users can understand how the source code or application works. This is done by the tool parsing through specifically formatted comments in the source code written by the coder. The output resulted from documentation tools is usually HTML, which is used to generate a website neatly documenting the code.

## JSDocs
The tool we will use to document the API in JavaScript has been chosen to be **JSDocs**, mainly due to its popularity. It is highly stable as it is among the oldest JavaScript documentation tools that is still actively updated. As such, it has also gained a widespread usage and adoption throughout the industry, including the leading software companies such as Google. Hence, learning to utilize JSDocs prepares all team members to code up to industry standards.

The rest of this page will layout a guide helping you get started with using JSDocs. If you would like to learn from their official website directly, visit : https://jsdoc.app

## Installing JSDocs
Open the terminal. If you would like to install JSDocs locally to the project's `package.json` file (under `devDependencies` as it is a dev tool), head over to your project's directory and type : 
`npm install --save-dev jsdoc`

If you'd like to install locally without updating `package.json`, then :
`npm install git+https://github.com/jsdoc/jsdoc.git`

If you want to install globally (note that `package.json` will not be updated) :
`npm install -g jsdoc`

## Basic Syntax
<code>
/**
 * Calculates the sum of two numbers
 *
 * @param {number} a - The augend
 * @param {number} b - The addend
 * @returns {number} The sum
 */
function sum(a, b) {
  return a + b
}
</code>

Above is the syntax for a basic function that calculates and returns the sum of two numbers.
The `/**` indicates the start of the function's documentation and `*/` indicates the end.
`*` in between are used to indicate separate lines.
`@param` is the tag used describe function's parameters and the curly braces 
Note that if you are in VSCode, due to a built-in feature, the editor will give you the option to autocomplete this format when you begin typing `/*` above a function's signature.