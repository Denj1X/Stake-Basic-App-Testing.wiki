# First Part
## Pre Requisites and details
For the first part, the tests will be entirely written in TypeScript programming language. When we want to rule the tests, we can run those commands: ```pnpm test``` or ```npx hardhat test```. The Unit and Integration are written in the same TypeScript file, ```Staking.ts```, which includes the tests for both ```Staking.sol``` and ```Token.sol``` smart contracts. The ```types.ts``` file includes the Mocha TypeScript test framework we will use. 

In the testing file, we will need these lines in order to test properly:
```
const { expect } = require("chai");
const { BigNumber } = require("ethers");
const { ethers } = require("hardhat");
```
When testing each smart contract, we will use ```describe``` 

## Unit testing
