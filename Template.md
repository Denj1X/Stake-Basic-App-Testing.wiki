Last year, when I started this project, I used this template: https://github.com/PaulRBerg/hardhat-template, because it was recommended by some developers. This is a Hardhat-based template for developing Solidity smart contracts, with sensible defaults. Now, there were some modifications for the template. Still, the old version works properly, except the CI/CD, which isn't necessary for our project. In case we don't want to use this template, we can still use the Hardhat environment, in this way:
- install the npm: ```sh
               $ pnpm test
                ```