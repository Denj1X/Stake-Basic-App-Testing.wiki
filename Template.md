Last year, when I started this project, I used this template: https://github.com/PaulRBerg/hardhat-template, because it was recommended by some developers. This is a Hardhat-based template for developing Solidity smart contracts, with sensible defaults. Now, there were some modifications for the template. Still, the old version works properly, except the CI/CD, which isn't necessary for our project. 

In case we don't want to use this template, without CI/CD, we can still use the Hardhat environment, in this way:
- install the npm: ```npm install```
- create a npm project: ```npm init --y```
- install the Hardhat environment: ```npm install --save-dev hardhat```
- create Hardhat project: ```npx hardhat init``` and choose "Create a Typescript project" or "Create a Javascript project", based on our choice
- the Hardhat project, with its own environment, will be created

_Timestamp 02-Apr-2024_