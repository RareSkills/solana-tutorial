# Solana Hello World (Installation and Troubleshooting)

![Solana Hello World](https://static.wixstatic.com/media/935a00_8b1bf6c7a2ec4a7a991c2334a103577c~mv2.jpg/v1/fill/w_1812,h_1360,fp_0.50_0.50,q_90,enc_auto/935a00_8b1bf6c7a2ec4a7a991c2334a103577c~mv2.jpg)

This is a Solana hello world tutorial. We will walk you through the steps to install Solana and troubleshoot issues that may arise.

**If you encounter an issue, please check the Troubleshooting section at the end of this article.**

## Installation steps

### **Install the Solana CLI and Anchor**

Anchor is a framework for Solana development. If you’ve used Hardhat to build and test Solidity contracts, you’ll use Anchor for the same tasks here.

Solana’s quick installer includes Rust, the Solana CLI, Anchor, Node.js, and Yarn. On a fresh installation, it also installs the Anchor Version Manager (AVM) and uses it to select the Anchor CLI version. We'll use Yarn to run the TypeScript tests. You can use npm or pnpm instead if preferred, just adjust the test commands accordingly. If you already have these tools, skip to the version checks below. On Windows, run the installer in an Ubuntu terminal under WSL. 

```bash
curl --proto '=https' --tlsv1.2 -sSfL https://solana-install.solana.workers.dev | bash
```

Open a new terminal and verify that they were all installed correctly.

```bash
anchor --version
solana --version
rustc --version
node --version
yarn --version
```

The versions we are using in this tutorial are Anchor CLI 1.2.2, Solana CLI 4.1.2 (Agave), and Rust 1.100.1. You can use AVM to install and select a specific version of Anchor, as shown below:

```bash
avm install 1.2.2
avm use 1.2.2
```


## Testing the installation

### Initialize and build an Anchor Program (for hello world)
Run anchor init to create a project named day_1. By default, `anchor init` splits the Rust program across several files and generates a Rust test. For this lesson, we’ll put the program in a single file, `lib.rs` using the template flag (`--template single`), generate a TypeScript test that uses Mocha (`--test-template mocha`), and use Yarn to install the test dependencies (`--package-manager yarn`)

```bash
anchor init day_1 --template single --test-template mocha --package-manager yarn
cd day_1
anchor build
```

Depending on your machine and internet connection, this step may take a while. This is also where you are likely to run into installation problems, so please see the troubleshooting section if necessary.

### Configure Solana to run on localhost
Point the Solana CLI at your local validator

```bash
# shell 1

solana config set --url localhost
solana config get
```

It should show you this:

![Successful test run](./images/local-validator-set-solana.png)

### Run the test validator node
Run the following command in a new shell, not in the Anchor project. But do not close the shell where you ran `anchor build`. This is running a local (test) Solana node instance on your machine:

```bash
# shell 2

solana-test-validator
```

### Ensure the program_id is synced with the Anchor key
Go back to the shell with the Anchor project and run the following command:

```bash
# shell 1

anchor keys sync
```

### Run the tests
Run this in the Anchor project. Anchor’s default Rust test uses LiteSVM to run the program without starting a local validator. That’s useful when you want to check the program’s behavior quickly. Here, we’ll test the program the way a TypeScript app would use it. Mocha runs our test, and the Anchor client sends transactions to the local validator. This lets us check that the client and program work together and watch the logs as each transaction runs.

```bash
# shell 1

anchor test --skip-local-validator
```

The command above runs the test for our program. If you have not already created a test wallet, Anchor will give you instructions for how to do so. We do not provide those instructions here because it will be dependent on your OS and file structure. You may also need to airdrop yourself some local SOL by running `solana airdrop 100 {YOUR_WALLET_ADDRESS}` in the terminal. You can get your wallet address by running `solana address` in the command line.

After running the test, the expected output is as follows:

![Successful test run](https://static.wixstatic.com/media/935a00_2a7ef8344f2f4b44a49d7cbeb25838ab~mv2.png/v1/fill/w_1480,h_280,al_c,q_90,usm_0.66_1.00_0.01,enc_auto/935a00_2a7ef8344f2f4b44a49d7cbeb25838ab~mv2.png)

## Hello World
Now let's make our program output "Hello, world!". Add the following line marked with `****NEW LINE HERE****` to `programs/day_1/src/lib.rs`.

```rust
use anchor_lang::prelude::*;

declare_id!("...");

#[program]
pub mod day_1 {
    use super::*;

    pub fn initialize(ctx: Context<Initialize>) -> Result<()> {
        msg!("Hello, world!"); // **** NEW LINE HERE ****
        Ok(())
    }
}

#[derive(Accounts)]
pub struct Initialize {}
```

### Before running the test again, kill the local validator process and restart it with:

```bash
solana-test-validator --reset
```

### Run the test again

```bash
anchor test --skip-local-validator
```

### Find the log file by running

```bash
ls .anchor/program-logs/
```

### Open that file to see the logged "Hello world"

![Program log "Hello world"](https://static.wixstatic.com/media/935a00_c67a788b24174d8a9d28c7ac8ce5ee36~mv2.png/v1/fill/w_740,h_145,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/935a00_c67a788b24174d8a9d28c7ac8ce5ee36~mv2.png)

## Realtime Solana logs
Alternatively, you can view the logs as they happen by opening a third shell and running:

```bash
# shell 3

solana logs
```

Now run the test again, and you should see the same message in the terminal where you ran `solana logs`.

## Questions and Answers

### Why do declare_id! and msg! have exclamation points after them?
In Rust, the exclamation point indicates that these are macros. We will revisit macros in a later tutorial.

### Do I need an initialize function?
No, that was autogenerated by the Anchor framework. You could name it whatever you like.

There is nothing special about the name initialize in this context, and so we can change the name to whatever we like. This is unlike some other keywords and languages, like how main is a special name in some languages, or how constructor is a special name in Solidity.

**Exercise**: *Try renaming `initialize` in `programs/day_1/src/lib.rs` and `initialize` in `tests/day_1.ts` to become `initialize2` and run the test again. See the change marked in the <span style="color:orange">orange circles</span> below.*


![Renaming excersise](https://static.wixstatic.com/media/935a00_cd564f43dbd94c15b15249e9083fa91b~mv2.png/v1/fill/w_740,h_201,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/935a00_cd564f43dbd94c15b15249e9083fa91b~mv2.png)

### Why do we run the test with --skip-local-validator?
When the tests run against a node, we will be able to query the node for state changes. If you are not able to get the node to run, it is okay to run `anchor test` without the `--skip-local-validator` flag. However, you will have a harder time developing and testing, so we recommend getting the local validator to work.

## Troubleshooting

### Error: Your configured rpc port: 8899 is already in use
You ran `anchor test` without `--skip-local-validator` while the validator is running in the background. Either turn off the validator and run `anchor test` or run `anchor test --skip-local-validator` with the validator running. Skip local validator means skip the temporary one it creates for the project, not the one running in the background.

### Error: RPC request error: cluster version query failed

```bash
Error: RPC request error: cluster version query failed: error sending request for url (http://localhost:8899/): error trying to connect: tcp connect error: Connection refused (os error 61)
There was a problem deploying: Output { status: ExitStatus(unix_wait_status(256)), stdout: "", stderr: "" }.
```

This means the `solana-test-validator` is not running in the background. Run `solana-test-validator` in another shell.

### I don't have corepack on my Mac despite having node.js
Run the following commands:

```bash
brew install corepack
```

**Credit**: [https://stackoverflow.com/questions/70082424/command-not-found-corepack-when-installing-yarn-on-node-v17-0-1](https://stackoverflow.com/questions/70082424/command-not-found-corepack-when-installing-yarn-on-node-v17-0-1)

## Learn more with RareSkills
This tutorial is the first in our free [Solana Course](https://www.rareskills.io/solana-tutorial).

*Originally Published February, 08, 2024*
