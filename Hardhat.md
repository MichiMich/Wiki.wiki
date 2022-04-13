
# install hardhat
npm:
`npm install --save-dev hardhat`
yarn:
`yarn add global hardhat-shorthand`


## installed dependencies

## hardhat-waffle
`npm install --save-dev @nomiclabs/hardhat-waffle`

### OpenZeppelin:
`npm install --save-dev @openzeppelin/hardhat-upgrades`
`npm install --save-dev @nomiclabs/hardhat-ethers ethers # peer dependencies`
`npm install --save-dev @openzeppelin/contracts`

### verfiy contracts
`npm install --save-dev @nomiclabs/hardhat-etherscan`
needs to be added to the hardhat.config.js file : `require("@nomiclabs/hardhat-etherscan");`

### require statement, chai - testing
`npm install --save-dev chai`

# Working with hardhat
## Create base
`npx hardhat` and choose "create a basic sample project"
## Deploy with hardhat
### specific networks like rinkeby
`npx hardhat deploy --network rinkeby`
### use local ganach network
open ganache locally, then run the scripts in ganache like:
`npx hardhat run yourScript.js --network localhost`
and it will be fired with local ganache

### Running js deploy scripts:
`npx hardhat run scripts/yourscriptname.js`

# Contract specific
## Contract size
`yarn add --dev hardhat-contract-sizer`

add at hardhat.config.js: `require('hardhat-contract-sizer');`

`yarn run hardhat size-contracts` shows the current contract size and the change to the previous size

`yarn run hardhat size-contracts --no-compile` without compiling contract


# Running tests
firing all scripts in your test folder:
`npx hardhat test`