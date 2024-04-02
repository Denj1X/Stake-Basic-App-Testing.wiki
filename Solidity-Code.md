## Programming Language

A Blockchain project can be implemented in other programming language, like: C++, Rust, Python, etc, but the most friendly programming language, for Ethereum projects, is the Solidity programming language. It is influenced by C++, Python, and JavaScript. 

## Smart Contracts
Smart contracts are digital contracts stored on a blockchain that are automatically executed when predetermined terms and conditions are met. Smart contracts work by following simple “if/when…then…” statements that are written into code on a blockchain. A network of computers executes the actions when predetermined conditions are met and verified. When we work with smart contracts in Hardhat, the Hardhat environment will give us smart contracts written in Solidity.

## Contracts implementation
- This is a basic staking app, for staking tokens and earning rewards. In order to do that, we will need to implement an ERC20-similar contract. An ```ERC20``` token contract keeps track of [fungible tokens](https://docs.openzeppelin.com/contracts/3.x/tokens#different-kinds-of-tokens): any one token is exactly equal to any other token; no tokens have special rights or behavior associated with them. In order to implement an ```ERC20``` contract, we will use ```OpenZeppelin```, a library for secure smart contract development

- In our case, we will use a basic ```ERC20``` contract. We will name this contract ```Token.sol```
  - It inherits the ```AccessControl``` contract, which gives the modifying rights only for the admin's address. 
  - Also, the ```ERC20Capped``` contract inherited most of the functions and methods from ```ERC20```
  - We won't have a problem whether including ```ERC20``` or not in the main contract, ```Staking.sol```.

Example of Solidity constructor for an ```ERC20``` contract, using the other contracts:
![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/b24837d8-8fce-421c-bd92-6092c1ed75f2)
![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/8a6d2186-c4a2-48ce-b4fa-c9b2c16b628b)


Most of the implementation explanation regarding the main contract, ```Staking.sol``` is on [README] (https://github.com/Denj1X/Stake-Basic-App-Testing?tab=readme-ov-file#readme).
Example of Solidity function from ```Staking.sol``` contract, the ```stake``` function:
```


## Compiling the code
When we compile the Solidity code, we will use the command: ```npx hardhat compile``` or ```pnpm compile```