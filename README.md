# Exploring-package.json

## Description
Initially, running ```npm``` start resulted in an error because the **index.js** file specified as the entry point did not yet exist. After creating **index.js** and adding a basic Express server, the application started successfully.
When running ```npm test```, Jest initially reported that no tests were found. This occurred because no test files were present in the project. After creating **a __tests__** directory and adding a sample test file, Jest successfully detected and ran the test. This demonstrated the correct use of **devDependencies** and npm scripts.
