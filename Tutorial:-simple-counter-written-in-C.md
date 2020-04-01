## Prerequisites:

 - Have Visual Studio Code installed, with `Elrond IDE` extension.
 - Have [erdpy](https://github.com/ElrondNetwork/erdpy) tools installed.

## Steps

#### Prepare and open workspace

```
$ mkdir myworkspace && cd myworkspace
$ code .
```

VS Code is now open.

#### Create a new project based on a template

In a VS Code terminal, issue the following:

```
$ erdpy templates
$ erdpy new --template="simple-counter" mycounter
```

The first command lists the available templates, while the second creates a new project called `mycounter` in the current workspace.

#### Build smart contract

Open file `counter.c`, hit `Ctrl+Shift+P`, and then run **Elrond - build contract**.

Alternatively, one can build from the terminal:

```
erdpy build ./mycounter
```

The build process creates additional files in the workspace (including the WASM bytecode).

#### Start node-debug

In the terminal, issue the following command:

```
$ erdpy nodedebug
```

Nodedebug is now started, listening at the default port.

#### Deploy on node-debug

Hit `Ctrl+Shift+P`, then run **Elrond - Open IDE**. A webview opens.

On **Debug** tab, click on **Deploy**. A form opens. Fill in, then confirm.

![Deploy](images/Tutorial_simple-counter-written-in-C/deploy.png)

#### Execute a function on node-debug: `increment()`

On **Debug** tab, click on **Run**. A form opens. Fill in, then confirm.

![Run](images/Tutorial_simple-counter-written-in-C/run.png)

#### Watch a variable on node-debug: `get()`

On **Debug** tab, click **Watch variables**. Fill in, then confirm.

![Watch](images/Tutorial_simple-counter-written-in-C/watch.png)

Then, click on **Refresh watched variables**. The new value of the counter should be displayed.


