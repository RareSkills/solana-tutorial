# Initializing Accounts in Solana and Anchor

![Storage in Solana](https://static.wixstatic.com/media/935a00_9b3ad24040c140d1bc4cfb2738faf1ca~mv2.jpg/v1/fill/w_1480,h_832,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/935a00_9b3ad24040c140d1bc4cfb2738faf1ca~mv2.jpg)
Up until this point, none of our tutorials have used "storage variables" or stored anything permanent.

In Solidity and Ethereum, a more exotic design pattern to store data is SSTORE2 or SSTORE3 where the data is stored in the bytecode of another smart contract.

In Solana, this is not an exotic design pattern, it is the norm!

Recall that we can update the bytecode of a Solana program if we hold the upgrade authority, unless the program is marked as immutable.

Solana uses the same mechanism for data storage.

Storage slots in Ethereum are effectively a massive key-value store:
```json
{
    key: [smart_contract_address, storage slot]
    value: 32_byte_slot // (for example: 0x00)
}
```

Solana’s model is similar. It is a massive key-value store where the “key” is a 32-byte address, usually represented as a base58-encoded string, and the value is an account whose data can be up to 10 MiB in size (or optionally hold nothing). It can be visualized as follows:
```json
{
    // key is a base58 encoded 32 byte sequence
    key: ETnqC8mvPRyUVXyXoph22EQ1GS5sTs1zndkn5eGMYWfs
    value: {
        data: 020000006ad1897139ac2bdb67a3c66a...
        // other fields are omitted
    }
}
```

In Ethereum, the bytecode of a smart contract and the storage variables of a smart contract are stored separately i.e. they are indexed differently and must be loaded using different APIs.

The following diagram shows how Ethereum maintains state. Each account is a leaf in a Merkle tree. Note that the "storage variables" are stored "inside" the account of the smart contract (Account 1).
![Ethereum Storage](https://static.wixstatic.com/media/935a00_97cc771466624c4e832364f800f9ca55~mv2.jpg/v1/fill/w_1480,h_1110,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/935a00_97cc771466624c4e832364f800f9ca55~mv2.jpg)
In Solana, **everything is an account** that can potentially hold data. Sometimes we refer to one account as a “program account” or another account as a “storage account.” Program accounts have their executable flag set to true, whereas storage accounts have their executable flag set to false.

Below, we can see Solana storage is a giant key-value store from Solana addresses to an account:
![Solana Accounts](https://static.wixstatic.com/media/935a00_6d6699f68686415db71640130e8e7344~mv2.jpg/v1/fill/w_1480,h_1110,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/935a00_6d6699f68686415db71640130e8e7344~mv2.jpg)

Imagine if Ethereum had no storage variables and smart contracts were mutable by default. To store data, you had to create other "smart contracts" and keep the data in their bytecode, then modify it when necessary. This is one mental model of Solana.

Another mental model for this is how everything is a file in Unix, just some files are executable. Solana accounts can be thought of as files. They hold content, but they also have metadata that indicates who owns the file, if it is executable, and so forth.

In Ethereum, storage variables are directly coupled to the smart contract. Unless a smart contract grants write or read access via public variables, delegatecall, or some setter method, by default, a storage variable can only be written to or read by a single contract (though anyone can read the storage variables off chain). In Solana, any program can read the data of an account passed to it, but only the program that owns the account can modify its data, provided the account is marked as writable.

The way storage is "tied to" a program is via the owner field.

In the image below, we see the account B is owned by the program account A. We know A is a program account because "executable" is set to `true`. This indicates that the data field of B will be storing data for A:
![program storage for solana](https://static.wixstatic.com/media/935a00_f849336947924da0a21ccb33e978d0ed~mv2.jpg/v1/fill/w_1480,h_1110,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/935a00_f849336947924da0a21ccb33e978d0ed~mv2.jpg)

## Solana storage accounts need to be initialized before they can be used
In Ethereum, we can directly write to a storage variable that we haven’t used before. However, in Solana, we have to create a storage account and allocate enough space for the data we intend to store before we can write to it.

It is possible to initialize and write to a Solana account in the same instruction. However, for this tutorial, we will initialize the account first and learn how to write to it in a subsequent tutorial.

## A basic storage example
Let's translate the following Solidity code to Solana:
```solidity
contract BasicStorage {
    struct MyStorage {
        uint64 x;
    }

    MyStorage public myStorage;

    function set(uint64 _x) external {
        myStorage.x = _x;
    }
} 
```
It may seem strange that we wrapped a single variable in a struct.

But in Solana programs, particularly those written using Anchor, account data is typically represented using structs. The reason is due to the flexibility of the account data. Since accounts are data blobs which can be quite large (up to 10 MiB), we need some "structure" to interpret the data, otherwise it is just a sequence of bytes with no meaning.

Behind the scenes, Anchor deserializes and serializes account data into structs when we try to read or write the data.

As mentioned above, we need to initialize the Solana account before we can use it, so before we implement the `set()` function, we need to write the `initialize()` function.

## Account initialization boilerplate code
Let’s create a new Anchor project called `basic_storage` using the single-file program template and TypeScript tests.
```sh
anchor init basic_storage --template single --test-template mocha
```

Below we have written the minimal code to initialize a `MyStorage` struct, which only holds one number, `x`. (See the struct `MyStorage` at the bottom of the code):
```rust
use anchor_lang::prelude::*;
use std::mem::size_of;

// Remember to replace this with your own Program ID
declare_id!("GLKUcCtHx6nkuDLTz5TNFrR4tt4wDNuk24Aid2GrDLC6");

#[program]
pub mod basic_storage {
    use super::*;

    pub fn initialize(ctx: Context<Initialize>) -> Result<()> {
        Ok(())
    }
}

#[derive(Accounts)]
pub struct Initialize<'info> {

    #[account(init,
              payer = signer,
              space=size_of::<MyStorage>() + 8,
              seeds = [],
              bump)]
    pub my_storage: Account<'info, MyStorage>,
    
    #[account(mut)]
    pub signer: Signer<'info>,

    pub system_program: Program<'info, System>,
}

#[account]
pub struct MyStorage {
    x: u64,
}
```
### 1) The initialize function
Note that there is no code in the `initialize()` function — in fact all it does is return `Ok(())`:

```rust
pub fn initialize(ctx: Context<Initialize>) -> Result<()> {
    Ok(())
}
```

<!-- ![Solana initialize program](https://static.wixstatic.com/media/935a00_92a7cce9e0ac44ffa7a996035060b4eb~mv2.png/v1/fill/w_1480,h_136,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/935a00_92a7cce9e0ac44ffa7a996035060b4eb~mv2.png) -->
It is not mandatory that functions for initializing accounts be empty, we could have custom logic. But for our example, it is empty. It is also not mandatory that functions which `initialize` accounts be called initialize, but it is a helpful name.

### 2) The Initialize struct
The `Initialize` Struct contains references to the resources needed to initialize an account:
+ `my_storage`: a struct of type `MyStorage` we are initializing.
+ `signer`: the wallet that provides the SOL required to make the new account rent-exempt. (We will discuss rent exemption in a later tutorial.)
+ `system_program`: we will discuss it later in this tutorial.
![Annotated Initialize struct](https://static.wixstatic.com/media/935a00_c5a51bc46f954b57b767299a8fb4817d~mv2.png/v1/fill/w_1480,h_1004,al_c,q_90,usm_0.66_1.00_0.01,enc_auto/935a00_c5a51bc46f954b57b767299a8fb4817d~mv2.png)

The `'info` keyword is a [Rust lifetime](https://doc.rust-lang.org/rust-by-example/scope/lifetime.html). That is a large topic and is best treated as boilerplate for now.

We will focus on the macro above `my_storage`, as this is where the action for initialization is happening.

### 3) The `my_storage` field in the Initialize struct
The attribute macro above the `my_storage` field (<span style="color:#8d28a4">purple arrow</span>) is how Anchor knows this transaction is intended to initialize this account (remember, an [attribute-like macro](https://www.rareskills.io/post/rust-attribute-derive-macro) starts with `#` and augments the struct with additional functionality):
![annotation of struct fields](https://static.wixstatic.com/media/935a00_48be1af69ce54df281456844ff5fbec7~mv2.png/v1/fill/w_1160,h_848,al_c,q_90,enc_auto/935a00_48be1af69ce54df281456844ff5fbec7~mv2.png)

The important keyword here is `init`.

When we `init` an account, we must supply additional information:
+ `payer` (<span style="color:#008aff">blue box</span>): who is paying the SOL for allocating storage. The signer is specified to be `mut` because their account balance will change, i.e. some SOL will be deducted from their account. Therefore, we annotate their account as "mutable."
+ `space` (<span style="color:Orange">orange box</span>): this indicates how much space to allocate for the account data. Since our `MyStorage` struct (<span style="color:Green">green box</span>) only contains a single `u64`, we can use `std::mem::size_of` to calculate its size. However, this approach does not work for all structs because their size in memory may differ from their serialized size. We discuss the additional 8 bytes (<span style="color:#c14c8a">pink box</span>) below.
+ `seeds` and `bump` (<span style="color:Red">red box</span>): A program can own multiple accounts. We use the seeds and bump together with the program ID to derive the address of the account we are initializing. The bump can be treated as boilerplate for now.
+ `+ 8` (<span style="color:#c14c8a">pink box</span>): A program can own accounts that store different types of data. Anchor uses a “discriminator” to distinguish one account type from another. The discriminator takes up 8 bytes by default, which is why we need to allocate an additional 8 bytes beyond the space our struct takes up.

This might seem like a lot to take in, don't worry. **Initializing an account can largely be treated as boilerplate for now.**

### 4) What is the system program?
The `system program` is a program built into the Solana runtime (a bit like an [Ethereum precompile](https://www.rareskills.io/post/solidity-precompiles)) that can create accounts, allocate space for them, assign ownership and transfer SOL between accounts it owns.

In our example, Anchor invokes the system program to create the `my_storage` account, allocate space for it, fund it with SOL from the signer and assign ownership to our `basic_storage` program.

### 5) MyStorage struct
Recall the data field inside the Solana account:
![data highlighted in solana account](https://static.wixstatic.com/media/935a00_e8d248aad3044b65b99cd2459b6edef4~mv2.jpg/v1/fill/w_1480,h_1110,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/935a00_e8d248aad3044b65b99cd2459b6edef4~mv2.jpg)
Under the hood, this is a byte sequence. The struct in the example above:

```rust
#[account]
pub struct MyStorage {
    x: u64,
}
```

<!-- ![mystorage struct](https://static.wixstatic.com/media/935a00_cf148c488d73448c8bcac500f6c72038~mv2.png/v1/fill/w_700,h_214,al_c,lg_1,q_85,enc_auto/935a00_cf148c488d73448c8bcac500f6c72038~mv2.png) -->
The struct gets serialized into a byte sequence and stored in the `data` field when written to. During a read, the `data` field is deserialized into the corresponding struct.

In our example, we are only using one variable in the struct, though we could add more, or variables of another type, if we wanted to.

The Solana runtime does not force us to use structs to store data. From Solana's perspective, the account just holds a data blob. However, Rust has a lot of convenient libraries for turning structs into data blobs and vice versa, so structs are the convention. Anchor is leveraging these libraries behind the scenes.

You are not required to use structs to use Solana accounts. It is possible to write sequence of bytes directly, but this is not a convenient way to store data.

The `#[account]` macro implements all the magic transparently.

### 6) Unit test initialization
The following Typescript code will run the Rust code above.
```typescript
import * as anchor from "@anchor-lang/core";
import { Program } from "@anchor-lang/core";
import { BasicStorage } from "../target/types/basic_storage";

describe("basic_storage", () => {
  anchor.setProvider(anchor.AnchorProvider.env());

  const program = anchor.workspace.BasicStorage as Program<BasicStorage>;

  it("Initializes the storage account", async () => {
    const seeds: Buffer[] = [];

    const [myStorage, _bump] =
      anchor.web3.PublicKey.findProgramAddressSync(
        seeds,
        program.programId
      );

    console.log("the storage account address is", myStorage.toBase58());

    await program.methods
      .initialize()
      .accountsPartial({ myStorage })
      .rpc();
  });
});
```
Here is the output of the unit test:
![solana account initialize test passing](https://static.wixstatic.com/media/935a00_b13897889ff345e1aef2f801f1d46cef~mv2.png/v1/fill/w_1480,h_272,al_c,q_90,usm_0.66_1.00_0.01,enc_auto/935a00_b13897889ff345e1aef2f801f1d46cef~mv2.png)

We will learn more about this in a following tutorial, but Solana requires us to specify in advance the accounts a transaction will interact with. Since we are interacting with the account that stores `MyStorage`, its address must be included in the transaction.

Although Anchor can automatically derive this address from the seeds specified in our Rust program, we calculated it ourselves in the test above using the following TypeScript code:
```typescript
const seeds: Buffer[] = [];
const [myStorage, _bump] =
    anchor.web3.PublicKey.findProgramAddressSync(seeds, program.programId);
```
Note that `seeds` is an empty array, just like it is in the Anchor program.

### Predicting the account address in Solana is like create2 in Ethereum
In Ethereum, the address of a contract created using `create2` is dependent on:
+ The address of the deploying contract.
+ A salt.
+ The hash of the contract's initialization code.

Predicting the address of initialized accounts in Solana is very similar except that it ignores the "bytecode". Specifically, it depends on:
+ The program ID of `basic_storage` (which is akin to the address of the deploying contract).
+ The `seeds` (which are akin to CREATE2’s salt).
+ The bump, which is an additional seed used to derive a valid PDA.

In all the examples in this tutorial, `seeds` is an empty array, but we will explore non-empty arrays in a later tutorial.

### Don't forget to convert my_storage to myStorage

Anchor silently converts Rust’s snake_case to TypeScript’s camelCase. When we supply `.accountsPartial({ myStorage: myStorage })` in TypeScript, we are "filling out" the `my_storage` field in the `Initialize` struct in Rust (<span style="color:Green">green circle</span> below). Anchor automatically fills in `system_program` and `signer`. In this example, Anchor can also derive `my_storage` automatically if we omit it.

![snake case to camel case conversions](https://static.wixstatic.com/media/935a00_cda7e1e9f41340e695496e45de9cbbad~mv2.png/v1/fill/w_1480,h_1012,al_c,q_90,usm_0.66_1.00_0.01,enc_auto/935a00_cda7e1e9f41340e695496e45de9cbbad~mv2.png)

## Anchor's init constraint prevents an already initialized account from being initialized again
If we could reinitialize an existing account, a user could potentially wipe its data. Thankfully, Anchor’s init constraint prevents us from initializing an account that is already initialized.

If you run the test a second time (without resetting the local validator), you will get the error screenshotted below.

Alternatively, you can run the following test if you aren't using the local validator:
```typescript
import * as anchor from "@anchor-lang/core";
import { Program } from "@anchor-lang/core";
import { BasicStorage } from "../target/types/basic_storage";

describe("basic_storage", () => {
  anchor.setProvider(anchor.AnchorProvider.env());

  const program = anchor.workspace.BasicStorage as Program<BasicStorage>;

  it("Attempts to initialize the storage account twice", async () => {
    const seeds: Buffer[] = [];
    const [myStorage, _bump] =
      anchor.web3.PublicKey.findProgramAddressSync(seeds, program.programId);

    // ********************************************
    // **** NOTE THAT WE CALL INITIALIZE TWICE ****
    // ********************************************
    await program.methods.initialize().accountsPartial({ myStorage }).rpc();
    await program.methods.initialize().accountsPartial({ myStorage }).rpc();
  });
});
```
When we run the test, the test fails because the second call to `initialize` throws an error. The expected output is as follows:
![solana account cannot be initialized twice](https://static.wixstatic.com/media/935a00_a5c4242d593a446fb842c6028b436221~mv2.png/v1/fill/w_1480,h_400,al_c,q_90,usm_0.66_1.00_0.01,enc_auto/935a00_a5c4242d593a446fb842c6028b436221~mv2.png)

## Don't forget to reset the validator if running the test multiple times
If you are running your tests against the same local network, the storage account created by the first test will still exist. You will need to reset the local network before running the initialization test again.

If you are using a manually started `solana-test-validator`, stop it and restart it with `solana-test-validator --reset`.

## Summary of initializing accounts
The need to initialize an account will likely feel unnatural to most EVM developers.

Don't worry, you'll see this code sequence over and over again, and it will become second nature after a while.

We've only looked at initializing storage in this tutorial, in the upcoming ones we will study reading, writing, and deleting storage. There will be plenty of opportunities to get an intuitive grasp for what all the code we looked at today does.

**Exercise:** modify `MyStorage` to hold `x` and `y` as if it were a cartesian coordinate. This means adding `y` to the `MyStorage` struct and changing them from `u64` to `i64`. You will not need to modify other parts of the code because `size_of` will recalculate the size for you. Be sure to reset the validator so that the original storage account gets erased and you aren't blocked from initializing the account again.

## Learn more with RareSkills
See our [Solana course](https://rareskills.io/solana-tutorial) to learn more.

*Originally Published February, 24, 2024*
