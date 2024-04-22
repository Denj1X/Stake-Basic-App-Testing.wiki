# Second part
## Pre Requisites and Details
For the second part, we will use tests written in TypeScript in the beginning, using two files: `Staking.ts` and a new one,`PerformanceTesting.ts`. The commands will be the same as the ones from the first part. We will remain with Mocha Typescript test framework. The main code will be the same for both files: the necessary `require` or imports from `hardhat`, `chai` or `ethers`, the same `describe` and `beforeEach` usings.

## Performance Testing
For this type of testing, there will be a different approach. As an example, in the `PerformanceTesting.ts` we have this test:
```
it("Should allow adding rewards", async function () {
    await staking.connect(owner).addReward(500);
    expect(await staking.totalRewardAmount()).to.equal(500);
 });
```
This looks like a Unit test at the first glance. But if we modify it in this way:
```
it("Should allow adding rewards", async function () {
    const tx = await staking.connect(owner).addReward(500);
    const receipt = await tx.wait();
    console.log(`Gas used for adding rewards: ${receipt.gasUsed.toString()}`);
    expect(await staking.totalRewardAmount()).to.equal(500);
 });
```
Very important to have `await` before `tw.wait()`, otherwise the `receipt` value would be `undefined`. We will have a `tx` variable which helps us in identifying the gas cost of the function. The "gas" concept is a bit complicated, because we should enter more in the blockchain theorem. In short terms, gas is a measure of how much it costs someone to transact on the blockchain. This cost is defined using the gas limit, which is the cost per unit of computation the user is willing to pay, and the gas price which is the cost per unit of computation they are willing to pay.
With the lines added in the test code, we can now see how much gas was used for the function `addReward`:

![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/7e5c85d8-df99-4c1c-8188-0e5609a110f6)

#### Possible improvements
Now the important question: can we make the gas cost lower?
Response: in general, no. A smart contract in Solidity is in general immutable, once deployed. This means we can't improve the contract methods by any means, without other deployment. There are 

_Timestamp 22-Apr-2024_