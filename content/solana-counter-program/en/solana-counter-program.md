# Solana counter tutorial: reading and writing data to accounts

![Writing Data to accounts in Anchor Solana](https://static.wixstatic.com/media/935a00_e7c40bb8964749c68bcb39e80aae9679~mv2.jpg/v1/fill/w_1480,h_832,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/935a00_e7c40bb8964749c68bcb39e80aae9679~mv2.jpg)

In our previous tutorial, we discussed how to initialize an account so that we could persist data in storage. This tutorial shows how to write to an account we have already initialized.

Below is the code from the previous tutorial on initializing Solana accounts. We have added a `set()` function to store a number in MyStorage and the associated Set struct.

The rest of the code is unchanged:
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

    // ****************************
    // *** THIS FUNCTION IS NEW ***
    // ****************************
    pub fn set(ctx: Context<Set>, new_x: u64) -> Result<()> {
        ctx.accounts.my_storage.x = new_x;
        Ok(())
    }
}

// **************************
// *** THIS STRUCT IS NEW ***
// **************************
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
**Exercise**: Modify the test to call `set()` with the argument `170`. This is the value for `x` in `MyStorage` that we are trying to persist. You need to call  `set()` after `initialize()`. Don't forget to make `170` a bignumber.

## The set() function explained

Below, we have slightly reordered the code to show the `set()` function, the `Set` struct, and the `MyStorage` struct close together:
![set() function explained](https://static.wixstatic.com/media/935a00_c11d3593c0004a659db5921808157f34~mv2.png/v1/fill/w_1480,h_714,al_c,q_90,usm_0.66_1.00_0.01,enc_auto/935a00_c11d3593c0004a659db5921808157f34~mv2.png)
We now explain how `ctx.accounts.my_storage.x = new_x` works:

+ The accounts field (top <span style="color:#008aff">blue box</span>) in ctx gives us access to all the fields in the `Set` struct. The `#[derive(Accounts)]` macro (lower <span style="color:#008aff">blue box</span>) generates the code Anchor uses to load and validate the accounts in the `Set` struct before executing the `set()` function.
+ The account `my_storage` (<span style="color:Orange">orange box</span>) is set to be mut or mutable (<span style="color:Green">green box</span>) because we intend to change a value in it, x (<span style="color:Red">red box</span>)

+ The field `my_storage` (<span style="color:Orange">orange box</span>) gives us access to the data in the `MyStorage` account (<span style="color:#c1c146">yellow box</span>) because we passed `MyStorage` as a generic parameter to Account. The names `my_storage` and `MyStorage` are for readability. They don’t need to be camel-cased variations of each other. What ties them together is illustrated with the <span style="color:#c1c146">yellow boxes</span> and <span style="color:#c1c146">yellow arrow</span>.

Essentially, when the TypeScript client calls `set()`, it passes the address of the `myStorage` account in the transaction. The Solana runtime loads that account, and Anchor deserializes its data into a `MyStorage` struct before `set()` runs. The function then updates `x`. After it returns `Ok(())`, Anchor serializes the struct back into the account's data. The change is saved only if the entire transaction succeeds.

## The Context struct Set
The `Context` struct for `set()` is considerably simpler than `initialize` because it only needs one resource: a mutable reference to the `MyStorage` account.

```rust
#[derive(Accounts)]
pub struct Set<'info> {
    #[account(mut, seeds = [], bump)]
    pub my_storage: Account<'info, MyStorage>,
}
```

<!-- ![Context Struct Set](https://static.wixstatic.com/media/935a00_38ac522d9abb4caea0b70248e7524656~mv2.png/v1/fill/w_1338,h_264,al_c,lg_1,q_85,enc_auto/935a00_38ac522d9abb4caea0b70248e7524656~mv2.png) -->
Recall, a Solana transaction must specify in advance which accounts it will access. The struct for the `set()` function specifies it will be mutably (`mut`) accessing the `my_storage` account.

The `seeds = []` and `bump` are used to derive the address of the account we will be modifying. Although the user is passing in the account for us, Anchor validates that the user is passing the correct account by re-deriving its address and comparing it to what the user provided.

You can treat `bump` as boilerplate for now. If you're curious, it is an extra byte added to the seeds so that the derived address falls off the Ed25519 curve. No private key exists for such an address, so only the program whose ID was used to derive it can sign for it.

Even though our Solana program could derive the address of the storage account on its own, the transaction still needs to include the `myStorage` account. Anchor can automatically derive and include this address for us. This requirement of the Solana runtime will be discussed in an upcoming tutorial.

## An alternative way to write the set function
If we were writing several variables to the account, it would be rather clumsy to keep writing `ctx.accounts.my_storage` over and over like so:
```rust
ctx.accounts.my_storage.x = new_x;
ctx.accounts.my_storage.y = new_y;
ctx.accounts.my_storage.z = new_z;
```
Instead, we can use a "mutable reference" (`&mut`) from Rust that gives us a "handle" on the value for us to manipulate. Consider the following rewrite of our `set(`) function:
```rust
pub fn set(ctx: Context<Set>, new_x: u64) -> Result<()> {
    let my_storage = &mut ctx.accounts.my_storage;
    my_storage.x = new_x;

    Ok(())
}
```
**Exercise**: Rerun the tests with the new set function. Don't forget to reset the validator if you are using a local testnet.

## Viewing our storage account
If you are running a local validator for the tests, you can view the account data with the following Solana command line instruction:
```bash
# replace the address with the one in your test
solana account 9opwLZhoPdEh12DYpksnSmKQ4HTPSAmMVnRZKymMfGvn
```
Replace the address with the one console logged from the unit tests.

The output is as follows:
![viewing our storage account](https://static.wixstatic.com/media/935a00_98f723c0f9a644cbb551cea8775b924b~mv2.png)
The first 8 bytes (<span style="color:Green">green box</span>) are the discriminator. Our test stored the number `170` in the struct, this has a hex representation of `aa` which is shown in the <span style="color:Red">red box</span>.

Of course, the command line is not the mechanism we want to use to view account data on the frontend, or if we want our program to view another program's account. This will be discussed in the following tutorial.

## Viewing our storage account from within the Rust Program
Reading our own storage value inside the Rust program however, is straightforward.

We add the following function to `pub mod basic_storage`:
```rust
pub fn print_x(ctx: Context<PrintX>) -> Result<()> {
    let x = ctx.accounts.my_storage.x;
    msg!("The value of x is {}", x);
    Ok(())
}
```
and then we add the following struct for `PrintX`
```rust
#[derive(Accounts)]
pub struct PrintX<'info> {
    pub my_storage: Account<'info, MyStorage>,
}
```
Note that `my_storage` does not have the `#[account(mut)]` macro because we don't need it to be mutable, we are just reading it.

We then add the following line to our test:
```typescript
await program.methods.printX().accounts({myStorage: myStorage}).rpc();
```
If you are running the `solana logs` in the background, you should see the number get printed.

**Exercise**: Write an increment function that reads `x` and stores `x + 1` back in `x`.

*Originally Published February, 25, 2024*