# The Solana clock and other "block" variables

![solana clock](https://static.wixstatic.com/media/935a00_55b04d2394f04f7781fdee936109b747~mv2.jpg/v1/fill/w_1480,h_832,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/935a00_55b04d2394f04f7781fdee936109b747~mv2.jpg)

Today we will cover the analogs of all the block variables from Solidity. Not all of them have 1-1 analogs. In Solidity, we have the following commonly used block variables:
+ block.timestamp
+ block.number
+ blockhash()

And the lesser known ones:
+ block.coinbase
+ block.basefee
+ block.chainid
+ block.difficulty / block.prevrandao

We assume you already know what they do, but they are explained in the [Solidity global variables doc](https://docs.soliditylang.org/en/latest/units-and-global-variables.html) if you need a refresher.

## block.timestamp in Solana

By utilizing the `unix_timestamp` field within the [Clock sysvar](https://docs.solanalabs.com/runtime/sysvars), we can access the block timestamp Solana.

**First we initialize a new Anchor project:**

```bash
anchor init sysvar --template single --test-template mocha
```

**Replace the initialize function with this:**

```rust
pub fn initialize(ctx: Context<Initialize>) -> Result<()> {
    let clock: Clock = Clock::get()?;
    msg!(
        "Block timestamp: {}",
        // Get block.timestamp
        clock.unix_timestamp,
    );
    Ok(())
}
```

Anchor's prelude module contains the Clock struct, which is automatically imported by default:
```rust
use anchor_lang::prelude::*;
```
Somewhat confusingly, the type returned by `unix_timestamp` is an `i64`, not a `u64` meaning it supports negative numbers even though time cannot be negative. Time deltas however can be negative.

### Getting the day of the week
Now let's create a program that tells us the current day of the week using the `unix_timestamp` from the Clock `sysvar`.

The [chrono](https://docs.rs/chrono/latest/chrono/) crate provides functionality for operations on dates and times in Rust.

Add the `chrono` crate as a dependency in our Cargo.toml file in the program directory `./sysvar/Cargo.toml`:

```rust
[dependencies]
chrono = "0.4.35"
```

**Import the `chrono` crate inside the `sysvar` module:**
```rust
// ...other code

#[program]
pub mod sysvar {
    use super::*;
    use chrono::*;  // new line here

    // ...
}
```
**Now, we add this function below to our program:**
```rust
pub fn get_day_of_the_week(
    _ctx: Context<Initialize>) -> Result<()> {

    let clock = Clock::get()?;
    let time_stamp = clock.unix_timestamp; // current timestamp

    let date_time = chrono::DateTime::from_timestamp(time_stamp, 0).unwrap();
    
    let day_of_the_week = date_time.weekday();

    msg!("Week day is: {}", day_of_the_week);

    Ok(())
}
```

We pass the current Unix timestamp from the `Clock` sysvar to `from_timestamp`, which returns `Some(DateTime<Utc>)` if the timestamp is in range and `None` otherwise. We then call `weekday()` on the `DateTime<Utc>` to get the day of the week in UTC.

**And update our test:**
```javascript
it("Get day of the week", async () => {
    const tx = await program.methods.getDayOfTheWeek().rpc();
    console.log("Your transaction signature", tx);
});
```

**Run the test again and get the following logs:**

```bash
Transaction executed in slot 36:
  Signature: 5HVAjmo85Yi3yeQX5t6fNorU1da4H1zvgcJN7BaiPGnRwQhjbKd5YHsVE8bppU9Bg2toF4iVBvhbwkAtMo4NJm7V
  Status: Ok
  Log Messages:
    Program H52ppiSyiZyYVn1Yr9DgeUKeChktUiPwDfuuo932Uqxy invoke [1]
    Program log: Instruction: GetDayOfTheWeek
    Program log: Week day is: Wed
    Program H52ppiSyiZyYVn1Yr9DgeUKeChktUiPwDfuuo932Uqxy consumed 1597 of 200000 compute units
```

<!-- ![test output](https://static.wixstatic.com/media/935a00_85c168cb57ae40b592c769bbebf27b2c~mv2.png/v1/fill/w_1480,h_232,al_c,lg_1,q_85,enc_auto/935a00_85c168cb57ae40b592c769bbebf27b2c~mv2.png) -->
Notice the "`Week day is: Wed`" log.

## block.number in Solana
Solana has a notion of a "slot number" which is very related to the "block number" but is not the same thing. 
The distinction between these will be covered in the following tutorial, so we defer a full discussion of how to get the "block number" until then.

## block.coinbase
In Ethereum, block.coinbase returns the block’s fee-recipient address. On the other hand, Solana uses a leader-based consensus mechanism which is a combination of both Proof of History (PoH) and Proof of Stake (PoS), removing the concept of mining. Instead, a [block or slot leader](https://docs.solana.com/cluster/leader-rotation) is appointed to validate transactions and propose blocks during certain intervals, under a system known as the [leader schedule](https://docs.solana.com/cluster/leader-rotation#leader-schedule-rotation). This schedule determines who will be the block producer at a certain time.

However, presently, there's no specific way to access the address of the block leader in Solana programs.

## blockhash
When building a Solana transaction, a client can call `getLatestBlockhash` to fetch a recent blockhash. The client includes that blockhash in the transaction before signing it.

The RPC response also includes `lastValidBlockHeight`, the last block height at which a transaction using that blockhash can still be included in a block. For example, if `lastValidBlockHeight` is 1,000, the transaction can still be included at block height 1,000. Once the chain reaches block height 1,001, the blockhash has expired.

To try this in the Anchor project, add the following test inside the existing describe block in `tests/sysvar.ts`:

```ts
it("Gets a recent blockhash", async () => {
  const { blockhash, lastValidBlockHeight } =
    await program.provider.connection.getLatestBlockhash("confirmed");

  console.log("Recent blockhash:", blockhash);
  console.log("Last valid block height:", lastValidBlockHeight);
});

```
Run `anchor test` from the project root. The test prints a recent blockhash from the local validator and its `lastValidBlockHeight`. Once the chain passes lastValidBlockHeight, the blockhash expires and validators reject transactions that use it.

![Passing Anchor test showing a Surfnet blockhash and a last valid block height of 213](./images/blockhash-output-compressed.png)
*In this example, the blockhash returned by our local test network is valid through block height `213` and expires at block height `214`.*

## block.gaslimit
On Solana Mainnet, the validator’s scheduler uses a [per-block limit of 50 million compute units (CUs)](https://solana.com/developers/docs/core/fees/compute-budget) to determine which transactions fit in a block. Each transaction also has its own limit on how many CUs it can consume during execution.

For **legacy and v0 transactions**, the runtime calculates the default transaction limit from its top-level instructions. Each instruction that invokes an SBF program contributes 200,000 CUs, and each instruction that invokes a native built-in program contributes 3,000 CUs. The total is capped at 1.4 million CUs. A client can override the default with a `SetComputeUnitLimit` instruction, subject to the same cap.

For **v1 transactions**, the client sets the compute unit limit directly in the transaction message. If the client omits the limit, it defaults to zero. A `SetComputeUnitLimit` instruction has no effect on the limit for a v1 transaction.

An on-chain Rust program can call `sol_remaining_compute_units()` to read how many CUs remain in the current transaction’s budget. Solana has no on-chain equivalent of `block.gaslimit` for reading the scheduler’s per-block limit.

## block.basefee
In Ethereum, the basefee is dynamic per EIP-1559; it is a function of previous block utilization. In Solana, the base price of a transaction is static, so there is no need for a variable like this.

## block.difficulty
Before the Merge, Ethereum’s block.difficulty exposed the difficulty of mining the current block. Since the Merge, the same opcode exposes block.prevrandao, a value derived from Ethereum’s consensus-layer randomness. Solana has no direct on-chain equivalent.

## block.chainid
Solana does not have a chain id because it is not an EVM compatible blockchain. The block.chainid is how Solidity smart contracts know if they are on a testnet, L2, mainnet or some other EVM compatible chain.


Solana runs separate clusters for [Devnet, Testnet, and Mainnet](https://docs.anza.xyz/clusters), but programs do not have a mechanism to know which one they are on. However, you can programatically adjust your code at deploy time using the Rust cfg feature to have different features depending on which cluster it is deployed to. Here is an example of [changing the program id depending on the cluster](https://solana.stackexchange.com/questions/848/how-to-have-a-different-program-id-depending-on-the-cluster).

## Learn more
This tutorial is part of our free [Solana course](https://www.rareskills.io/solana-tutorial).

*Originally Published February, 18, 2024*