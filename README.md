# Alkemi Settlement Contract

> Authoritative Solidity settlement contract for the Alkemi protocol (scaffold). Truffle · OpenZeppelin.

<p>
<img src="https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white" alt="Solidity" />
<img src="https://img.shields.io/badge/Truffle-5E464D?style=flat-square&logo=truffle&logoColor=white" alt="Truffle" />
</p>

**About this repo:** Scaffold for the contract that performs final settlement between protocol components, fed by the [oracle contract](https://github.com/warbuxx87/alkemi-oracle-contract). Started by me in 2019. The original README follows.

---

<details open>
<summary><b>Original README</b></summary>

# Alkemi Settlement Contract

[![Documentation](https://img.shields.io/badge/documentation-yes-brightgreen.svg)](https://alkemi.atlassian.net/wiki/spaces/EI/pages/3014874/Settlement+Smart+Contract)

This contract is authoritative and performs the full settlement action on the Alkemi protocol between all components.

## This project uses:
- [Truffle v5](https://truffleframework.com/)
- [Ganache](https://truffleframework.com/ganache)
- [EthLint (a.k.a. Solium)](https://github.com/duaraghav8/Ethlint)
- [OpenZeppelin](https://github.com/OpenZeppelin/openzeppelin-solidity)

### Installation

1. Install Truffle and Ganache CLI globally.

```javascript
npm install -g truffle@beta
npm install -g ganache-cli
```

2. Create a `.env` file in the root directory and add your private key.

### Commands:

```
Compile contracts:                  truffle compile
Migrate contracts:                  truffle migrate
Test contracts:                     truffle test
Run lint, solium, and truffle test: npm run test
```

### Repo Structure
It is important to note that the project follows the standard Truffle project structure and the directories of interest are:

*   `contracts`: Holds all the Solidity contracts
*   `migrations`: Contains scripts describing the steps of migration
*   `test`: Stores all the contract tests

### Settlement Event Breakdown:

1. The Smart Contract waits for the current settlement id to be voted on ( signed ) by oracles.

2. After receiving a majority vote ( >= 51% consensus ) on the settlement id and hash to pass the voting process it sets a flag preventing the exchange containers from performing any trade updates until the settlement event is over.

3. The smart contract receives the book summary information from the oracles and writes the requirements for the settlement process.

4. Each exchange requests the book summary information from the Alkemi smart contract. The exchange first must send it’s surplus balance + 2/3 of its profit for the settlement period to the appropriate liquidity reserve ( this info will be available on the Alkemi Smart Contract ).

5. Once the exchange has met its settlement requirement. The Smart Contract responds by debiting a corresponding liquidity reserve to meet the imbalance on the exchange's book from the settlement period and tells the Reserve Smart Contract to transfer the balance to the exchange wallet.

6. If any of the exchanges have not met their settlement requirement. The Insurance pool will cover the discrepancy from its reserves, and liquidate the responsible exchange’s collateral pool.  

7. After all, settlements have been completed for all participating exchanges in the settlement period The Alkemi Smart Contract concludes the settlement period, establishes a new settlement id and allows containers to begin trading once again.

## Author

👤 **Ryan Breen**

* Twitter: [@ryanbreen87](https://twitter.com/ryanbreen87)
* Github: [@warbuxx](https://github.com/warbuxx)


## 📝 License

Copyright © 2019 [Alkemi](https://github.com/project-alkemi).

This project is [MIT](https://opensource.org/licenses/MIT) licensed.


</details>
