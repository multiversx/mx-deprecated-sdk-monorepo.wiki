## Prerequisites

Make sure you have latest version of `erdpy` installed. Follow the installation steps described [here](https://github.com/ElrondNetwork/erdpy#installation).

## Using the command line tools

### Code and build

Create a new folder and add a Solidity contract in it. For example the [Subcurrency / Coin contract](https://solidity.readthedocs.io/en/v0.5.10/introduction-to-smart-contracts.html#subcurrency-example):

```
$ mkdir mycoin
$ cd mycoin
$ touch contract.sol
```

After pasting the Solidity code into `contract.sol`, issue the following `erdpy` command to build it.

```
$ erdpy build
```

This command will also download the required dependencies ([SOLL](https://github.com/second-state/soll) compiler and a subset of LLVM) to a folder called `~/ElrondSCTools`.

At first, you should see the following Solidity build error:

```
Invalid numeric literal '1e60'.
```

This is because SOLL compiler does not have yet a full support for Solidity. Enter the code in `contract.sol`,  edit the line `require(amount < 1e60);` to `require(amount < 12345);` and issue the build command again. You can see a number of files generated in the directory.

### Optional: write a simple interaction script in Python to smoke test the contract:

```
$ mkdir myinteractions
$ cd myinteractions
$ touch mycoin.py
```

Paste the following Python code to `mycoin.py`:

```
import logging

from erdpy.projects import ProjectSol
from erdpy.environments import DebugEnvironment
from erdpy.contracts import SmartContract
from erdpy.accounts import Account

logger = logging.getLogger("examples")

if __name__ == '__main__':
    logging.basicConfig(level=logging.DEBUG)

    project = ProjectSol("../mycoin")
    project.build(debug=True)
    bytecode = project.get_bytecode()
    contract = SmartContract(bytecode=bytecode)

    environment = DebugEnvironment()

    # A flow defines the desired steps to interact with the contract.
    def myflow():
        alice = Account("aaaaaaaa112233441122334411223344112233441122334411223344aaaaaaaa")
        bob = Account("bbbbbbbb112233441122334411223344112233441122334411223344bbbbbbbb")
        carol = Account("cccccccc112233441122334411223344112233441122334411223344cccccccc")

        tx, address = environment.deploy_contract(contract, owner=alice)
        logger.info("Tx hash: %s", tx)
        logger.info("Contract address: %s", address)
        
        # This results in revert("Insufficient balance.")
        environment.execute_contract(contract, bob, "send(address,uint256)", [carol.address_formatted(), 1000])
        # Mint
        environment.execute_contract(contract, alice, "mint(address,uint256)", [bob.address_formatted(), 500])
        environment.execute_contract(contract, alice, "mint(address,uint256)", [carol.address_formatted(), 500])
        # Transfer some coins
        environment.execute_contract(contract, bob, "send(address,uint256)", [carol.address_formatted(), 200])

    # This is how we run a defined flow.
    environment.run_flow(myflow)
```

Then, in the command line, run the interaction:

```
python3 -m mycoin
```

Inspect the output.

### Deploy the contract

In order to deploy the contract on Elrond Testnet, make sure it is built and issue the following command:

```
cd mycoin
erdpy deploy --owner="address-hex-encoded" --pem="path-to-pem-file" --proxy="https://wallet-api.elrond.com"
```

Example:

```
erdpy deploy --owner="8eb27b2bcaedc6de11793cf0625a4f8d64bf7ac84753a0b6c5d6ceb2be7eb39d" --pem="alice.pem" --proxy="https://wallet-api.elrond.com"
```

Make sure you save and note down the address of the smart contract.

### Interact with the contract

```
erdpy call address-of-the-contract --function="mint(address,uint256)" --caller="path-to-pem-file" --pem="path-to-pem-file" --proxy="https://wallet-api.elrond.com" --arguments 100 recipient-address-hex 
```

Example:

```
erdpy call 000000000000000005001d80d94d25a77b5a9a6295d260e3c0e4b53ee8cbb39d --function="mint(address,uint256)" --caller="8eb27b2bcaedc6de11793cf0625a4f8d64bf7ac84753a0b6c5d6ceb2be7eb39d" --pem="alice.pem" --proxy="https://wallet-api.elrond.com" --arguments 0xc2981474860ebd42f9da812a41dcace8a0c2fdac52e3a66a45603821ca4c6d43 100
```

## Using Elrond IDE

TODO.