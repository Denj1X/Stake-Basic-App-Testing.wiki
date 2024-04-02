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
The `it` function will be used for each test, very important to be `async`. To verify if the smart contract was deployed properly, we can use `console.log(staking.deployed());` in the `it` function.

Example of `it` function with deployment check:
```
it("You can't create a stake with 0 coins", async () => {
	console.log(staking.deployed());
    await expect(staking.stake(BigNumber.from("0"))).to.be.revertedWith(
      "Amount to be staked must be a pozitive number!"
    );
  });
```

And this is how a valid deployment should look like, in the terminal:
![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/2b5a26a9-60ea-4972-afe9-473e66d0d85c)
![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/0401c113-f19b-4d45-9c75-f720df32672d)

As you can see above, the variables and functions which are green, after the local deployment, can be used for testing. Also, the contract address is saved in HEX.
![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/fae7e6e9-b892-473c-848c-2e3fed925862)

The `to` variable which is `null` from above can be kept in this way, as long as we don't work with a live network.

## Unit testing
For `Staking.sol`, the Unit Tests will be for functions: `stake`, `unstake`, `addReward`, `withdrawReward`, `reinvestReward` and `computeReward`. The Unit Tests are used for testing the functionalities, separately. We have examples of Unit Tests down below:
### stake
```
it("You can't create a stake with 0 coins", async () => {
    await expect(staking.stake(BigNumber.from("0"))).to.be.revertedWith(
      "Amount to be staked must be a pozitive number!"
    );
  }); 
```
### unstake
```
it("The transaction will be reverted because the user unstake a bigger amount", async () => {
    await expect(staking.unstake(BigNumber.from("10"))).to.be.revertedWith(
      "You don't have enough staked amount to unstake!"
    );
  });
```
### withdrawReward
```
it("The stake amount should not be 0 before withdrawing the reward", async () => {
    await expect(staking.withdrawReward()).to.be.revertedWith(
      "You must stake before withdrawing the reward!"
    );
  });
```
### reinvestReward
```
it("You can't reinvest if stake amount is 0", async () => {
    await expect(staking.connect(user1).reinvestReward()).to.be.revertedWith(
      "You must stake before reinvesting the reward!"
    );
  });
```
### addReward
```
it("The reward amount to be added should be positive", async () => {
    await expect(staking.addReward(BigNumber.from("0"))).to.be.revertedWith(
      "Amount to be added must be a pozitive number!"
    );
  });
```
### computeReward
```
it("The stake amount should not be 0 before computing the reward", async () => {
    await expect(
      staking.computeReward(stakingOwner.address)
    ).to.be.revertedWith("User must stake before computing the reward!");
  });
```

## Integration Testing
For Integration part, there have been implemented a few tests, which use multiple functions from the deployed smart contracts, to check if it works.
### `Staking.sol`
```
it("Reinvest test", async () => {
    const transferTX = await staking.transfer(
      user1.address,
      BigNumber.from("100000")
    );
    await transferTX.wait();

    // add reward
    const addRewardTx = await staking.addReward(BigNumber.from("10000"));
    await addRewardTx.wait();

    const stakeTx = await staking.connect(user1).stake(BigNumber.from("10000"));
    await stakeTx.wait();

    let initialUserData = await staking.users(user1.address);

    expect(initialUserData.rewardAmount).to.eq(BigNumber.from("0"));
    expect(initialUserData.stakedAmount).to.eq(BigNumber.from("10000"));

    // add 10 seconds to have time to gather reward
    await ethers.provider.send("evm_increaseTime", [10]);
    // force mine the next block
    await ethers.provider.send("evm_mine", []);

    const reinvestTx = await staking.connect(user1).reinvestReward();
    await reinvestTx.wait();

    let finalUserData = await staking.users(user1.address);

    expect(await staking.totalStakedAmount()).to.be.gt(BigNumber.from("10000"));
    expect(finalUserData.stakedAmount).to.be.gt(BigNumber.from("10000"));
    expect(finalUserData.rewardAmount).to.eq(BigNumber.from("0"));
  });
```
```
it("After you unstake and withdraw reward try to stake", async () => {
    const transferTX = await staking.transfer(
      user1.address,
      BigNumber.from("100000")
    );
    await transferTX.wait();

    // add reward
    const addRewardTx = await staking.addReward(BigNumber.from("10000"));
    await addRewardTx.wait();

    const stakeTx = await staking.connect(user1).stake(BigNumber.from("10000"));
    await stakeTx.wait();

    const unstakeTx = await staking
      .connect(user1)
      .unstake(BigNumber.from("5000"));
    await unstakeTx.wait();

    const withdrawTx = await staking.connect(user1).withdrawReward();
    await withdrawTx.wait();

    // get balance after unstake half of staked amount and withdraw reward
    let initialBalance = await staking.balanceOf(user1.address);

    const secondStakeTx = await staking
      .connect(user1)
      .stake(BigNumber.from("5000"));
    await secondStakeTx.wait();

    let ownerData = await staking.users(user1.address);

    // get the balance after staking another 5000 coints
    let finalBalance = await staking.balanceOf(user1.address);

    expect(await staking.totalStakedAmount()).to.eq(BigNumber.from("10000"));
    expect(ownerData.stakedAmount).to.eq(BigNumber.from("10000"));
    expect(ownerData.rewardAmount).to.not.eq(BigNumber.from("0"));
    expect(initialBalance).to.eq(finalBalance.add(BigNumber.from("5000")));
  });
```

### `Token.sol`
```
it("Should burn tokens correctly", async function () {
		await token.mint(addr1.address, 1000);
		const initialSupply = await token.totalSupply();
		await token.burn(addr1.address, 500);
		expect(await token.balanceOf(addr1.address)).to.equal(500);
		expect(await token.totalSupply()).to.equal(initialSupply.sub(500));
	  });
```

## Conclusions
In total, we have 23 tests (Unit + Integration), which all work properly.
![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/485b03a4-8194-428c-8a8c-4ae1b1c24708)

_Timestamp 02-Apr-2024_