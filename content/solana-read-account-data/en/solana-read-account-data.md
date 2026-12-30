# Read account data with Solana web3 js and Anchor

![Read Account Data](https://static.wixstatic.com/media/935a00_90cc4c7788d745c5b1b4a78fffcea8cf~mv2.jpg/v1/fill/w_1480,h_832,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/935a00_90cc4c7788d745c5b1b4a78fffcea8cf~mv2.jpg)
This tutorial shows how to read account data directly from the Solana web3 Javascript client so that a web app could read it on the frontend.

In the previous tutorial we used `solana account <account address>` to read the data we wrote, but this won't work if we are building a dApp on a website.

Instead, we need to derive the storage account's address from its seeds and the program ID, then fetch and deserialize its data using Anchor. We will also fetch an account's raw bytes using Solana web3.js.

Imagine in Ethereum we wanted to avoid using public variables or view functions, but still wanted to show their values on the frontend. To view the value in storage variables without making them public or adding a view function, we would instead use the `getStorageAt(contract_address, slot)` API. We are going to do something similar in Solana, except that instead of passing in the `(contract_address, slot)` pair, we pass in the address of the storage account. In our example, we derive this address using the program ID and an empty array of seeds.

Here is the Rust code from the previous tutorial. It initializes `MyStorage` and writes to `x` using the `set` function. We will not modify it in this tutorial:
```rust
use anchor_lang::prelude::*;
use std::mem::size_of;

declare_id!("GLKUcCtHx6nkuDLTz5TNFrR4tt4wDNuk24Aid2GrDLC6");

#[program]
pub mod basic_storage {
    use super::*;

    pub fn initialize(ctx: Context<Initialize>) -> Result<()> {
        Ok(())
    }

    pub fn set(ctx: Context<Set>, new_x: u64) -> Result<()> {
        ctx.accounts.my_storage.x = new_x;
        Ok(())
    }
}

#[derive(Accounts)]
pub struct Set<'info> {
    #[account(mut, seeds = [], bump)]
    pub my_storage: Account<'info, MyStorage>,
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
The following is the Typescript unit test that:
1) initializes the account
2) writes `170` to storage
3) reads the value back using the `fetch` function:
```typescript
import * as anchor from "@anchor-lang/core";
import { Program } from "@anchor-lang/core";
import { BasicStorage } from "../target/types/basic_storage";

describe("basic_storage", () => {
  anchor.setProvider(anchor.AnchorProvider.env());

  const program = anchor.workspace.BasicStorage as Program<BasicStorage>;

  it("Writes and reads the value of x", async () => {
    const [myStorage] = anchor.web3.PublicKey.findProgramAddressSync(
      [],
      program.programId
    );

    console.log("the storage account address is", myStorage.toBase58());

    await program.methods.initialize().rpc();
    await program.methods.set(new anchor.BN(170)).rpc();

    // ***********************************
    // *** NEW CODE TO READ THE STRUCT ***
    // ***********************************
    const myStorageStruct = await program.account.myStorage.fetch(myStorage);

    console.log("The value of x is:", myStorageStruct.x.toString());
  });
});
```
Viewing an account in Anchor can be done with:

```typescript
let myStorageStruct = await program.account.myStorage.fetch(myStorage);
console.log("The value of x is:", myStorageStruct.x.toString());
```
We calculated the address of the `MyStorage` account earlier using `findProgramAddressSync()`. When we pass this address to `fetch()`, Anchor retrieves the account data and deserializes it into a TypeScript object.

To understand how Anchor converts the serialized account data into a TypeScript object, let’s take a look at the IDL in `target/idl/basic_storage.json`. Towards the bottom of the JSON, we can see the definition of the `MyStorage` struct:

```json
"accounts": [
  {
    "name": "MyStorage",
    "discriminator": [28, 242, 59, 133, 67, 25, 49, 40]
  }
],
"types": [
  {
    "name": "MyStorage",
    "type": {
      "kind": "struct",
      "fields": [
        {
          "name": "x",
          "type": "u64"
        }
      ]
    }
  }
]
```
The accounts section contains the name and discriminator of the account, while the types section describes the layout of its data. Anchor uses the discriminator to check that the account data is of the expected type and the struct definition to deserialize it.

<!-- ![accounts struct](https://static.wixstatic.com/media/935a00_3b121a3b1adb4f899a82e125607c64c5~mv2.png/v1/fill/w_700,h_578,al_c,q_90,usm_0.66_1.00_0.01,enc_auto/935a00_3b121a3b1adb4f899a82e125607c64c5~mv2.png) -->

**This method requires us to know the layout of the account data, which Anchor obtains from the IDL. We don’t need to have created or initialized the account ourselves.**

If we pick a random account on Solana and try to deserialize it as `MyStorage`, the deserialization will almost certainly fail. Later in this article, we will read the account data in a more “raw” manner.


How do we use `fetch()` to read an account created by another program?

## Fetching data from accounts created by Anchor Solana programs
If we know the IDL of another program that was created with Anchor, we can conveniently read its account data.

Let’s initialize another program named `other_program` in another shell. 

```bash
anchor init other_program --template single --test-template mocha
```

We will have it initialize an account that stores a single boolean variable in a struct called `TrueOrFalse`, then set the variable to true.

```rust
use anchor_lang::prelude::*;
use std::mem::size_of;

// replace this Program Id with your own program ID
declare_id!("4z4dduMSFKFJDnUAKaHnbhHySK8x1PwgArUBXzksjwa8");

#[program]
pub mod other_program {
    use super::*;

    pub fn initialize(ctx: Context<Initialize>) -> Result<()> {
        Ok(())
    }

    pub fn setbool(ctx: Context<SetFlag>, flag: bool) -> Result<()> {
        ctx.accounts.true_or_false.flag = flag;
        Ok(())
    }
}

#[derive(Accounts)]
pub struct Initialize<'info> {
    #[account(mut)]
    signer: Signer<'info>,

    system_program: Program<'info, System>,

    #[account(init, payer = signer, space = size_of::<TrueOrFalse>() + 8, seeds=[], bump)]
    true_or_false: Account<'info, TrueOrFalse>,
}

#[derive(Accounts)]
pub struct SetFlag<'info> {
    #[account(mut)]
    true_or_false: Account<'info, TrueOrFalse>, 
}

#[account]
pub struct TrueOrFalse {
    flag: bool,
}
```
**Typescript code:**
```typescript
import * as anchor from "@anchor-lang/core";
import { Program } from "@anchor-lang/core";
import { OtherProgram } from "../target/types/other_program";

describe("other_program", () => {
  anchor.setProvider(anchor.AnchorProvider.env());

  const program = anchor.workspace.OtherProgram as Program<OtherProgram>;

  it("Is initialized!", async () => {
    const seeds = []
    const [TrueOrFalse, _bump] = anchor.web3.PublicKey.findProgramAddressSync(seeds, program.programId);

    console.log("address: ", program.programId.toBase58());

    await program.methods.initialize().accountsPartial({ trueOrFalse: TrueOrFalse }).rpc();
    await program.methods.setbool(true).accountsPartial({ trueOrFalse: TrueOrFalse }).rpc();
  });
});
```

Both projects must run their tests against the same local validator. Otherwise, the account created by `other_program` may not exist when we attempt to read it from the read project.

Start a local validator in a separate terminal and leave it running:
```bash
solana-test-validator
```

From the other_program directory, run:
```bash 
anchor test --skip-local-validator
```
The `--skip-local-validator` flag prevents Anchor from starting another local validator.


### read program
In another shell, create another program. We'll call it `read`. 

```bash
anchor init read --template single --test-template mocha
```

We are only going to use the Typescript code to read the `TrueOrFalse` struct of `other_program`, no Rust is used. This simulates reading from another program's storage account.

The layout of our directory is as follows:
```bash
parent_dir/
∟ other_program/
∟ read/
```

The following code reads the `TrueOrFalse` account created by `other_program`.

+ We first load the IDL generated when we built `other_program`. The IDL contains the program ID and the definition of the `TrueOrFalse` struct.
+ We then use the program ID and an empty array of seeds to derive the account's address, just as we did in the `basic_storage` example.
+ Finally, we call `fetch()` to retrieve and deserialize the account data.

> Make sure the paths to the IDL and the generated TypeScript type match your directory structure as shown in the example code below.

```typescript
import * as anchor from "@anchor-lang/core";
import { OtherProgram } from "../../other_program/target/types/other_program";

describe("read", () => {
  anchor.setProvider(anchor.AnchorProvider.env());

  it("Reads the account created by other_program", async () => {
    // Load the other program's IDL
    const otherIdl = JSON.parse(
      require("fs").readFileSync(
        "../other_program/target/idl/other_program.json",
        "utf8"
      )
    );

    const otherProgram = new anchor.Program<OtherProgram>(otherIdl);

    const [trueOrFalseAcc] =
      anchor.web3.PublicKey.findProgramAddressSync(
        [],
        otherProgram.programId
      );

    const otherStorageStruct =
      await otherProgram.account.trueOrFalse.fetch(trueOrFalseAcc);

    console.log("The value of flag is:", otherStorageStruct.flag);
  });
});
```
With the same local validator still running, execute the following command from the read directory:
```bash
anchor test --skip-local-validator
```

The expected output is as follows:
![output](https://static.wixstatic.com/media/935a00_3fdf24ed318d4767b952aa9ae5bbc925~mv2.png/v1/fill/w_700,h_294,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/935a00_3fdf24ed318d4767b952aa9ae5bbc925~mv2.png)

**We can read an account created by another program using `fetch()` as long as we have an IDL that describes the account and its data matches the serialization format Anchor expects.**

## Fetching the data for an arbitrary account
We can use the `getAccountInfo()` method from Solana’s web3.js library to retrieve an account’s data without knowing its IDL.

Let’s return to our `basic_storage` program and add the following code to our TypeScript test after calling `set()`:

```typescript
const accountInfo =
  await program.provider.connection.getAccountInfo(myStorage);

if (accountInfo === null) {
  throw new Error("Account not found");
}

console.log(accountInfo.data);
```

Below we show the expected output of running the test again:
![Expected output logs](https://static.wixstatic.com/media/935a00_7c3968c4f5cd4968849e1d30b5d24263~mv2.png/v1/fill/w_1480,h_586,al_c,q_90,usm_0.66_1.00_0.01,enc_auto/935a00_7c3968c4f5cd4968849e1d30b5d24263~mv2.png)

The first eight bytes are the account discriminator. The next eight bytes represent the `u64` value of `x` in little-endian format. The hexadecimal value `aa` is equivalent to the decimal value `170` we stored using `set()`.


The next step is to parse the data buffer, which is not something we will cover here.

Solana does not enforce a particular serialization format for account data. Anchor uses Borsh by default to serialize account structs. If a program uses a different serialization format, we will need to deserialize its account data according to that format.

## Continue learning Solana
You can see the rest of our [Solana course](http://rareskills.io/solana-tutorial) here.

*Originally Published February, 26, 2024*
