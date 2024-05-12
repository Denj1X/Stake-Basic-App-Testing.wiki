# Last Part
For the last part, we will need the contracts' addresses. We can get the address by using ```staking.address``` or ```token.address``` in one of the testing files. After we get the contracts' adresses, we will be able to use different different tools, for static analyzers. Also, ideally would be to delete what went wrong, like the upgradable implementation. When removing the upgradable parts, we need to clean the project. The best option for cleaning is to run the command ```npx hardhat clean``` which will remove the created artifacts. In general, the artifacts are used when testing the smart contract or interacting with it.

## SolidityScan and Security Audit for Smart Contracts
SolidityScan is an advanced smart contract scanning tool designed to uncover vulnerabilities and proactively address risks within the smart contract. The QuickScan version is the free version for users/developers. After you enter their site, press the button ```Run a QuickScan```, then you will have an user interface, where you will choose your Blockchain and your Testnet chain. In our case, we will choose Sepolia testnet. It should look like below:

![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/85787195-cd77-4bfe-8d42-1d868cdb9f0a)

After the ```Start Scan``` is pressed we will see how much secure the smart contract is.

![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/0b4e44a0-3936-4922-936d-0ec388d8e7c3)

Down below, we have ```Threat Score``` given by ```ThreatScan```, which helps us in identifying vulnerabilities.

![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/34d0adc3-c29b-44aa-8ad9-39d7898ae3c1)

In this way, we can make the code more secure, to gain more trust from clients.

## Code Coverage
Lastly, but important, code coverage is a metric that can help you understand how much of your source is tested. It's a very useful metric that can help you assess the quality of your test suite. In order to get the code coverage, we need to run the commands ```pnpm coverage``` or ```npx hardhat coverage```. After that, you need to copy the whole path to see to code coverage.

![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/318c8718-0608-4a31-91fe-d3ad1a227337)

Then, we can access for each smart contract its own code coverage.

![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/493aee87-2be7-4384-9fb8-5923f73442e1)

![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/b32c590c-2cde-447e-89e2-0cf68f31b219)

![image](https://github.com/Denj1X/Stake-Basic-App-Testing/assets/91908820/a277c596-0416-4ed1-83b5-47813eb0551f)

## References
1. [SolidityScan](https://solidityscan.com/) _(accessed 21/04/2024)_

_Timestamp 12-May-2024_
