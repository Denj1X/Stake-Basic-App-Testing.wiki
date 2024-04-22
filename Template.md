## Pre Requisites

Last year, when I started this project, I used this template: https://github.com/PaulRBerg/hardhat-template, because it was recommended by some developers. This is a Hardhat-based template for developing Solidity smart contracts, with sensible defaults. Now, there were some modifications for the template. Still, the old version works properly, except the CI/CD, which isn't necessary for our project. 

In case we don't want to use this template, without CI/CD, we can still use the Hardhat environment, in this way:
- install the npm: ```npm install```
- create a npm project: ```npm init --y```
- install the Hardhat environment: ```npm install --save-dev hardhat```
- create Hardhat project: ```npx hardhat init``` and choose "Create a Typescript project" or "Create a Javascript project", based on our choice
- the Hardhat project, with its own environment, will be created

## Hardhat with PowerShell:
When we run the command ```npx hardhat``` we will use something similarly to a help menu. Some of them will be used, whenever we want to either compile the Solidity contracts or the tests.
![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/72729300-23a6-43af-807f-a0510c29f2db)
![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/636bb4ba-b823-448d-b760-f473aba7367e)

_Timestamp 02-Apr-2024_