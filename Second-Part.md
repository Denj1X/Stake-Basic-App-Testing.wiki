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
Answer: in general, no. When a smart contract is deployed, it becomes a part of the blockchain’s immutable ledger, and its code and state are stored across countless nodes. The consensus mechanism ensures that once a transaction is added to the blockchain, it’s practically impossible to alter or delete it. 
However, contracts aren’t static entities. While the code itself is static, smart contracts often interact with external data sources, APIs, and other contracts. These interactions can introduce dynamism and change into the contract’s behavior, and here’s where the notion of immutability can be challenged.

#### Proxy pattern
Developers use upgradability patterns to allow changes to certain aspects of a contract while preserving its overall structure. Proxy contracts and contract factories are used to manage contract logic upgrades. While the core contract address remains unchanged, its functionality can be enhanced or corrected over time.

Down below we will have an implementation for the proxy contract for ```Token.sol```:
```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.19;

import "openzeppelin-contracts-upgradeable/contracts/token/ERC20/ERC20Upgradeable.sol";
import "openzeppelin-contracts-upgradeable/contracts/access/OwnableUpgradeable.sol";
import "openzeppelin-contracts-upgradeable/contracts/token/ERC20/extensions/ERC20PermitUpgradeable.sol";
import "openzeppelin-contracts-upgradeable/contracts/proxy/utils/Initializable.sol";
import "openzeppelin-contracts-upgradeable/contracts/proxy/utils/UUPSUpgradeable.sol";

contract MyToken is Initializable, ERC20Upgradeable, OwnableUpgradeable, ERC20PermitUpgradeable, UUPSUpgradeable {
    /// @custom:oz-upgrades-unsafe-allow constructor
    constructor() {
        _disableInitializers();
    }

    function initialize(address initialOwner) initializer public {
        __ERC20_init("MyToken", "MTK");
        __Ownable_init(initialOwner);
        __ERC20Permit_init("MyToken");
        __UUPSUpgradeable_init();

        _mint(msg.sender, 1000000 * 10 ** decimals());
    }

    function mint(address to, uint256 amount) public onlyOwner {
        _mint(to, amount);
    }

    function _authorizeUpgrade(address newImplementation)
        internal
        onlyOwner
        override
    {}
}
```
However, when it comes to performance testing, it is not recommended to use proxy patterns for making the contract upgradable. As some examples, after using a proxy pattern, the gas cost exceeded 80000 gas. In conclusion, for less gas, it is recommended to keep the smart contracts immutable. So, we had to go back to the initial implementation.

_Timestamp 22-Apr-2024_