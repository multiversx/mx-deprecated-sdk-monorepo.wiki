## Prerequisites:

 - Have [erdpy](https://github.com/ElrondNetwork/erdpy) tools installed.

## Steps

#### Create the project:

```
erdpy new --template="simple-counter" --directory="./examples" mycounter
```

#### Build the project:

```
erdpy --verbose build ./examples/mycounter
```

#### Deploy the contract:

```
erdpy --verbose deploy ./examples/mycounter --pem="./examples/keys/alice.pem" --proxy="https://wallet-api.elrond.com"
```

Inspect the contract address in the output and note it down. 

#### Make calls against the contract

Use the previosuly returned contract address to call the `increment` function. Do this several times.

```
erdpy --verbose call 000000000000000005001d80d94d25a77b5a9a6295d260e3c0e4b53ee8cbb39d --pem="./examples/keys/alice.pem" --function="increment" --proxy="https://wallet-api.elrond.com"
```

#### Query contract state

Upon running the `increment` function several times, let's query the counter variable.

```
erdpy --verbose query 000000000000000005001d80d94d25a77b5a9a6295d260e3c0e4b53ee8cbb39d --function="get" --proxy="https://wallet-api.elrond.com"
```