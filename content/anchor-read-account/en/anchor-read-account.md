# Reading Another Anchor Program's Account Data On Chain

In Solidity, reading another contract's storage from within a contract requires calling a function that returns the value, such as the getter function Solidity automatically generates for public state variables. In Solana, an off-chain client can read a storage account directly. This tutorial shows how an on-chain Solana program can read the data in an account it does not own.

We will set up two programs: `data_holder` and `data_reader`. `data_holder` will initialize and own a PDA with data that `data_reader` will read.

## Set up the `data_holder` program storing the data: Shell 1

```bash
anchor init data_holder --template single --test-template mocha
```

The following code is a basic Solana program that initializes account `Storage` with `u64` field `x` and stores the value 9 in it at initialization:

```rust
use anchor_lang::prelude::*;

// Replace the ID with your own program ID
declare_id!("4DKNN3XnUJEkhn2HKm1PMVVV3Em9HKuMhbYZZ9bdAkAR");

#[program]
pub mod data_holder {
    use super::*;

    pub fn initialize(ctx: Context<Initialize>) -> Result<()> {
        // Store the value that data_reader will read
        ctx.accounts.storage.x = 9;
        Ok(())
    }
}

#[derive(Accounts)]
pub struct Initialize<'info> {
    #[account(
        init,
        payer = signer,
        space = 8 + Storage::INIT_SPACE, // 8 bytes for the discriminator
        seeds = [],
        bump
    )]
    pub storage: Account<'info, Storage>,

    #[account(mut)]
    pub signer: Signer<'info>,

    pub system_program: Program<'info, System>,
}

// data_reader will use this same struct definition
// to deserialize the account data
#[account]
#[derive(InitSpace)]
pub struct Storage {
    x: u64,
}
```

Typescript code:
```typescript
import * as anchor from "@anchor-lang/core";
import { Program } from "@anchor-lang/core";
import { DataHolder } from "../target/types/data_holder";

describe("data-holder", () => {
  anchor.setProvider(anchor.AnchorProvider.env());

  const program = anchor.workspace.DataHolder as Program<DataHolder>;

  it("Initializes the storage account with x set to 9", async () => {
    // Derive the address of the storage account
    const [storage] = anchor.web3.PublicKey.findProgramAddressSync(
      [],
      program.programId
    );

    await program.methods.initialize().rpc();

    // Read the stored value from the TypeScript client
    const storageStruct = await program.account.storage.fetch(storage);

    console.log("The value of x is: ", storageStruct.x.toString());

    // We will pass this address to data_reader
    console.log("Storage account address: ", storage.toBase58());
  });
});
```

**The test will print out the address of the PDA, we will refer to this address shortly:**

![PDA output](https://cdn.rareskills.io/github-images/3e3477f9a531a5a8-706568_78de30cddc5c48cf851a6c6e3deb73f4_mv2.png)

## Reader
For `data_reader` to read another account, the address of that account needs to be included in the transaction. Anchor makes the account available to `data_reader` through the `Context` struct. This is no different from passing any other kind of account.

Data in accounts is stored as serialized bytes. By default, Anchor uses a serialization format called Borsh (Binary Object Representation Serializer for Hashing), which defines how data types are converted into bytes and back.

To deserialize the account data using Anchor, the `data_reader` program needs a compatible Rust struct definition. We will use the following account definition, which is identical to the `Storage` struct in `data_holder`:

```rust
#[account]
pub struct Storage {
    x: u64,
}
```

This struct is identical to the one in `data_holder`. Since we are using Anchor's default account discriminator, even the name must be the same (we will get into the details of why later). The code to read the account is in the following two lines, we'll see the complete code later:

```rust
let mut data_slice: &[u8] = &data_account.data.borrow();

let data_struct: Storage = 
    AccountDeserialize::try_deserialize(
        &mut data_slice,
    )?;
```

The `data_slice` contains the raw bytes of the account data. If you run `solana account <pda address> --url localhost` using the PDA address printed by the `data_holder` test, you can see the data there, including the number `9` we stored, highlighted in the<span style="color: red">red</span> box:

![terminal output of solana \<pda address\> including number 9](https://cdn.rareskills.io/github-images/68c367eaa848e5b5-706568_77a38c0aa64845f5bc3e4ae32f1a6ca3_mv2.png)

The first 8 bytes in the <span style="color: #c1c146">yellow</span> box are the account discriminator, which we will describe later.

The deserialization happens at this step:

```rust
let data_struct: Storage =
    AccountDeserialize::try_deserialize(
        &mut data_slice,
    )?;
```

Specifying `Storage` as the type of `data_struct` tells Anchor which struct to use when deserializing the account data.

Now let's create a separate Anchor project in a new folder:

```bash
anchor init data_reader --template single --test-template mocha
```
Run this from the parent directory containing `data_holder`.

Here is the complete Rust code:

```rust
use anchor_lang::prelude::*;

// Replace the Program ID with your own Program ID
declare_id!("HjJ1Rqsth5uxA6HKNGy8VVRvwK4W7aFgmQsss7UxePBw");

#[program]
pub mod data_reader {
    use super::*;

    pub fn read_other_data(
        ctx: Context<ReadOtherData>,
    ) -> Result<()> {

        let data_account = &ctx.accounts.other_data;

        if data_account.data_is_empty() {
            return err!(MyError::NoData);
        }

        let mut data_slice: &[u8] = &data_account.data.borrow();

        let data_struct: Storage =
            AccountDeserialize::try_deserialize(
                &mut data_slice,
            )?;

        msg!("The value of x is: {}", data_struct.x);

        Ok(())
    }
}
    
#[error_code]
pub enum MyError {
    #[msg("No data")]
    NoData,
}

#[derive(Accounts)]
pub struct ReadOtherData<'info> {
    /// CHECK: We manually deserialize the account data.
    /// This example does not verify the account's owner or address.
    other_data: UncheckedAccount<'info>,
}

#[account]
pub struct Storage {
    x: u64,
}
```
> We use `UncheckedAccount` because we want to manually deserialize the account data. For simplicity, we are not yet checking whether the account belongs to `data_holder`. We will discuss why this is important at the end of the tutorial. 

And here is the test code to run it. Be sure to change the address of the PDA in the code below:

```typescript
import * as anchor from "@anchor-lang/core";
import { Program } from "@anchor-lang/core";
import { DataReader } from "../target/types/data_reader";

describe("data-reader", () => {
  anchor.setProvider(anchor.AnchorProvider.env());

  const program = anchor.workspace
    .DataReader as Program<DataReader>;

it("Reads the storage account owned by data_holder", async () => {
    // CHANGE THIS TO THE ADDRESS OF THE PDA OF
    // DATA ACCOUNT HOLDER
    const otherStorageAddress ="HRGqGCLXxLryZav2SeKJKqBWYs8Ne7ppJxf3MLM3Y71E";

    const pub_key_other_storage = new anchor.web3.PublicKey(
      otherStorageAddress
    );

    const tx = await program.methods
      .readOtherData()
      .accounts({ otherData: pub_key_other_storage })
      .rpc();
    });
});
```

To test reading another program's account data:

1. Start a local validator in a separate terminal and leave it running.

```bash
solana-test-validator
```
2. From the `data_holder` directory, run:
```bash
anchor test --skip-local-validator
```
3. Copy the printed address of the `Storage` account and assign it to `otherStorageAddress` in the `data_reader` test.
4. In another terminal, run:

```bash
solana logs --url localhost
```
5. From the data_reader directory, run:
```bash
anchor test --skip-local-validator
```
Both programs must use the same running validator so that the account initialized by `data_holder` is available to `data_reader`.
    
The following should be visible in the Solana logs:

![Program log : The value of x is: 9](https://cdn.rareskills.io/github-images/d8dcd521415c83b9-706568_11a4451dda4a4e1198bd3d4fe2187f4a_mv2.png)
    
### What happens if we don't give the structs the same name?
If you change the `Storage` struct in `data_reader` to a name other than `Storage`, say `Storage2` and try to read the account, the following error will occur:

![Error: AnchorError caused by account: Storage2](https://cdn.rareskills.io/github-images/f4fe0f85aec6ab24-706568_ef3a6822311d4958bdbd08d6866a05db_mv2.png)

By default, Anchor computes the account discriminator by taking the first eight bytes of the SHA-256 hash of `account:` followed by the struct name. For example, the discriminator for `Storage` is the first eight bytes of the SHA-256 hash of `account:Storage`.
**The account discriminator does not depend on the variables in the struct.**

When Anchor reads the account, it checks the first eight bytes (the account discriminator) to see if it matches the account discriminator of the struct definition it is using locally to deserialize the data. If they do not match, Anchor will not deserialize the data.

Checking the account discriminator is a safeguard against the client accidentally passing in the wrong account type. However, a matching discriminator does not guarantee that the account has the expected fields or belongs to the expected program.
    
## Deserializing a larger struct into a smaller one can succeed
Anchor checks whether the account discriminator matches and then attempts to deserialize the account data using the struct defined in the reading program. It does not compare the field names or data types of the two struct definitions.

### Case 1: Anchor does not check if the struct field name matches
Let's change `x` field in the `Storage` struct in `data_reader` to `y`, leaving the `Storage` struct in `data_holder` unchanged:

```rust
// data_reader

#[account]
pub struct Storage {
    y: u64,
}
```

We will also have to change the log line as follows:

```rust
msg!("The value of y is: {}", data_struct.y);
```

When we re-run the test, it successfully reads the data:

```bash
Program log: Instruction: ReadOtherData
Program log: The value of y is: 9
```
    
<!-- ![The value of y is: 9](https://cdn.rareskills.io/github-images/b42a242a7cb51956-706568_592017189d1344ffad907e2f27d38b2c_mv2.png) -->
    
### Case 2: Anchor does not compare the data types of the two structs
Now let's change data type of `y` in `Storage` in `data_reader` to `u32` even though the original struct is `u64`.

```rust
// data_reader

#[account]
pub struct Storage {
    y: u32,
}
```

When we run the test, Anchor still successfully parse the account data.

```bash
Program log: Instruction: ReadOtherData
Program log: The value of y using u32 is: 9
```
    
<!-- ![The value of y using u32 is: 9](https://cdn.rareskills.io/github-images/aab7494a82d83e2e-706568_9dbe0c8099744461bfaa81d91a74c1d5_mv2.png) -->
    
The reason this "succeeded" is because of how the data is laid out:
    
![terminal output of solana \<pda address\> including number 9](https://cdn.rareskills.io/github-images/e02179aa1048d1b9-706568_714ca0dee0e142ad8a9a076f74145dd1_mv2.png)

Borsh serializes integers in little-endian order, meaning the least significant byte comes first. The `u64` value `9` is stored as the following eight bytes:

```txt
09 00 00 00 00 00 00 00
```
When we deserialize this value as a `u32`, only the first four bytes are read:
```txt
09 00 00 00
```
These four bytes also represent the number 9, which is why the reading program prints the expected value.

Of course, if we were to store a value in `x` that `u32` cannot hold, such as $2^{32}$, then our reading program will print wrong number.


**Exercise**: Change the value stored by `data_holder` to $2^{32}$. Reset the local validator and rerun the tests for `data_holder` and `data_reader`. The way to raise a number to a power in Rust is `let result = u64::pow(base, exponent)`. For example, `let result = u64::pow(2, 32);`. See what value gets logged by `data_reader`.


### Case 3: Parsing more data than is there
The storage account is 16 bytes large. It holds 8 byte for the account discriminator, and 8 bytes for the `u64` variable. If we try to read more data than is there, such as by defining a struct with values that require more than 16 bytes to hold, the deserialization on read will fail:

```rust
#[account]
pub struct Storage {
    y: u64,
    z: u64,
}
```
    
The struct above requires 16 bytes to store y and z, but an additional 8 bytes are needed to hold the account discriminator, making the account 24 bytes large.
    
![Error: AnchorError occured. Error Code: AccountDidNotDeserialize](https://cdn.rareskills.io/github-images/0e3433688c767757-706568_2a92b44a77a1427682c2d896efb077df_mv2.png)
    
## Parsing Anchor account data summary
When reading data from an external account, Anchor checks whether the account discriminator matches and attempts to deserialize the remaining bytes according to the struct used as the type for `try_deserialize`:

```rust
let data_struct: Storage =
    AccountDeserialize::try_deserialize(
        &mut data_slice,
    )?;
```
Anchor does not compare the field names or data types of the original struct with those of the struct used to read the account.

Under the hood, Borsh serializes the fields of a struct in the order in which they are declared. The field names and their Rust types are not stored alongside the serialized values.

## Not all data accounts follow Anchor's convention
Solana does not require the use of account discriminators. Solana programs written in raw Rust — without the Anchor framework — will likely store their data in a way that is not directly compatible with the Anchor's serialization method which `AccountDeserialize::try_deserialize` implements. To deserialize non-anchor data, the dev must know in advance the serialization method used — there is no enforced universal convention in the Solana ecosystem.


## Exercise caution when reading data from arbitrary accounts
Solana programs are upgradeable by default. The manner in which they store data in their accounts could change at any time which could break the program that is reading from them.

Accepting data from arbitrary accounts is dangerous — one should generally check the account is owned by a trusted program before reading the data from it.


*Originally Published May, 7, 2024*