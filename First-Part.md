# First Part
## Pre Requisites and Details
For the first part, the tests will be entirely written in TypeScript programming language. When we want to rule the tests, we can run those commands: ```pnpm test``` or ```npx hardhat test```. The Unit and Integration are written in the same TypeScript file, ```Staking.ts```, which includes the tests for both ```Staking.sol``` and ```Token.sol``` smart contracts. The ```types.ts``` file includes the Mocha TypeScript test framework we will use. 

In the testing file, we will need these lines in order to test properly:
```
const { expect } = require("chai");
const { BigNumber } = require("ethers");
const { ethers } = require("hardhat");
```
When testing each smart contract, we will use `describe` function. This will help us to know which smart contract we are testing. Inside, we will declare necessary variables for each smart contract, because those smart contracts will be deployed on the local Hardhat network. After variables declaration, we will use a hook function from Mocha, `beforeEach` which will help us in deploying the smart contract before each test.

Example of `beforeEach` for testing `Staking.sol`:
```
beforeEach(async () => {
    const [owner, addr1, addr2] = await ethers.getSigners();
    const Staking = await ethers.getContractFactory("Staking");
    staking = await Staking.deploy(
      name,
      symbol,
      initialSupply,
      cap,
      rewardRate
    );
    await staking.deployed();
    stakingOwner = owner;
    user1 = addr1;
    user2 = addr2;
  });
```
The `it` function will be used for each test, very important to be `async`. To verify if the smart contract was deployed properly, we can use `console.log(staking.deployed());` in the 'it' function.

## Unit testing
