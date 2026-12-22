# Introduction to Solana Compute Units and Transaction Fees

![Solana Compute Units](https://static.wixstatic.com/media/935a00_16bc80fd8b6d4b4eb9a0b49fd5ed0cb0~mv2.jpeg/v1/fill/w_1480,h_832,al_c,q_85,usm_0.66_1.00_0.01,enc_auto/935a00_16bc80fd8b6d4b4eb9a0b49fd5ed0cb0~mv2.jpeg)

In Ethereum, the price of a transaction is computed as $\text{gasUsed} \times \text{effectiveGasPrice}$. This tells us how much Ether will be spent to include the transaction on the blockchain. Before a transaction is sent, the sender specifies a gas limit and must be able to cover the maximum fee. The sender pays for gas used. If the transaction runs out of gas, its execution reverts and the gas is still charged.

Unlike on EVM chains, Solana opcodes consume “compute units” (arguably a better name). A legacy or `v0` transaction with a single instruction calling a deployed program gets a default limit of `200,000` compute units. A `v1` transaction sets its limit directly in the transaction message. If the limit is omitted in `v1`, it defaults to zero. In any of these formats, if a transaction exceeds its compute unit limit, it fails and its instruction state changes are rolled back.

In Ethereum, both computation and storage operations consume gas. In Solana, account storage and execution have separate costs, so the pricing of persistent data in Solana is a different topic of discussion.


From the perspective of measuring the work done by opcodes, Ethereum and Solana behave similarly.

Both chains execute compiled bytecode. Ethereum uses EVM bytecode, and Solana uses Solana Bytecode Format (sBPF), which is derived from [eBPF](https://en.wikipedia.org/wiki/Berkeley_Packet_Filter).

Ethereum assigns different gas costs to different opcodes. In Solana, the runtime counts sBPF instructions in compute units, and system calls can consume additional compute units.



## What to do when you don't have enough compute units
When performing heavy computational operations that cannot be done below the limit, the traditional strategy is to "save your work" and do it in multiple transactions. 

The "save your work" part needs to be put into permanent storage, which is not something we've covered yet. This is similar to if you were trying to iterate over a massive loop in Ethereum; you'd have a storage variable for the index you left off at, and a storage variable saving the computation done up to that point.

## Compute unit optimization
As we already know, Solana uses compute units to limit how much work a transaction can do and stop code that would otherwise run forever. A transaction can request up to 1.4 million compute units. If it exceeds its compute unit limit, execution stops, the transaction’s instruction state changes are rolled back, and the fee is still charged. This prevents an attacker from using a single transaction to keep a validator busy indefinitely.

However, unlike on EVM chains, the compute units a Solana transaction actually uses do not affect its fee. For legacy and `v0` transactions, the priority fee is calculated using the requested compute unit limit and the price per compute unit. In `v1`, the transaction specifies the priority fee directly in lamports. For example, if two transactions each have one signature and no priority fee, they both cost `5,000` lamports even if one uses `400` compute units and the other uses `200,000`.

The number of signatures affects the transaction’s base fee. Solana charges 5,000 lamports per signature, plus an optional priority fee. Our example has one transaction signature and no priority fee, so it costs 5,000 lamports.

We can see this in action with a program whose instruction body only returns successfully `Okay(())`. Create an Anchor project `anchor init compute_unit --template single --test-template mocha` and replace the `program/lib.rs` file with the code below:
```rust
use anchor_lang::prelude::*;

// Replace this with your own program ID.
declare_id!("6CCLqLGeyExCFegJDjRDirWQRRSbM5XNq3yKvmaWS2ZC");

#[program]
pub mod compute_unit {
    use super::*;

    pub fn initialize(_ctx: Context<Initialize>) -> Result<()> {
        // Measure the baseline cost of calling an instruction with an empty body.
        Ok(())
    }
}

#[derive(Accounts)]
pub struct Initialize {}
```

### Update the test file:
Run `anchor keys sync` to sync the program ID, and replace `tests/compute_unit.ts` with the following TypeScript test:

```javascript
import * as anchor from "@anchor-lang/core";
import { Program } from "@anchor-lang/core";
import { assert } from "chai";
import { ComputeUnit } from "../target/types/compute_unit";

describe("compute_unit", () => {
  // Use the RPC endpoint and wallet configured by Anchor.
  anchor.setProvider(anchor.AnchorProvider.env());

  const program = anchor.workspace.ComputeUnit as Program<ComputeUnit>;

 it("reports the payer balance, transaction fee, and compute units", async () => {
    const sig = await program.methods
      .initialize()
      .rpc({ commitment: "confirmed" });

    const tx = await program.provider.connection.getTransaction(sig, {
      commitment: "confirmed",
      maxSupportedTransactionVersion: 0,
    });

    if (!tx?.meta) {
      throw new Error("Transaction metadata is unavailable");
    }

    const { preBalances, postBalances, fee, computeUnitsConsumed } = tx.meta;

    // The fee payer is the first account in the transaction.
    console.log("Before (lamports, approx.):", preBalances[0]);
    console.log("After (lamports, approx.):", postBalances[0]);
    console.log("Fee (lamports):", fee);
    console.log("Compute units consumed:", computeUnitsConsumed);

    assert.lengthOf(tx.transaction.signatures, 1);
    assert.equal(fee, 5_000);
    assert.isNumber(computeUnitsConsumed);
  });
});
```

Run: `solana logs` in a separate terminal in the same directory if you don't already have it running.

When we run `anchor test --skip-local-validator` we get this output as the test logs and Solana validator logs:
```bash
# test logs
		compute_unit
Before (lamports, approx.): 499999999648316740
After (lamports, approx.): 499999999648311740
Fee (lamports): 5000
Compute units consumed: 185



# solana logs
Transaction executed in slot 225:
  Signature: 3SQgQ4EsnL45wizzVvG3jFnTw4M3v4XFnFpMEmFdNkjQiUaVeBGKWGW5FeVw56L4q47YNuKWk9NAdYWhncZqH5SL
  Status: Ok
  Log Messages:
    Program 4ZdKAmEkwZSxhi2bfG6oBw9XqSwUHbfKnFX92hmsEkRY invoke [1]
    Program log: Instruction: Initialize
    Program 4ZdKAmEkwZSxhi2bfG6oBw9XqSwUHbfKnFX92hmsEkRY consumed 185 of 200000 compute units
    Program 4ZdKAmEkwZSxhi2bfG6oBw9XqSwUHbfKnFX92hmsEkRY success
```
The transaction fee is `5000` lamports because we use only one signature (that of our default provider wallet) and pay no priority fee. This is consistent with what we established above, i.e. `1 * 5000 = 5000`. Also notice that the transaction consumes 185 compute units. The fee is calculated independently of the compute units consumed.

Now, let's add some complexity to our program and see what happens:
```rust
pub fn initialize(_ctx: Context<Initialize>) -> Result<()> {
    // Add five values so we can compare this instruction with the empty one.
    let mut values = Vec::new();
    values.push(1);
    values.push(2);
    values.push(3);
    values.push(4);
    values.push(5);

    // Keep the compiler from treating the vector as unused during the benchmark.
    std::hint::black_box(values.as_slice());

    Ok(())
}
```
Surely, this should make some difference to our transaction fee right?

When we run `anchor test --skip-local-validator` we get this output as the test logs and Solana validator logs:
```bash
# test logs
  compute_unit
Before (lamports, approx.): 499999999576196350
After (lamports, approx.): 499999999576191360
Fee (lamports): 5000
Compute units consumed: 378
    ✔ reports the payer balance, transaction fee, and compute units (238ms)


  1 passing (240ms)

✨  Done in 1.28s.


# solana logs
Transaction executed in slot 32170:
  Signature: 4LQifQ8teBPoZZsVAGZCng1GuRyNUzq2Uj56HL8SAr2hPVQ2hKy1igidM3qhCaAoG7JR77Mvy2WBF8fbeHCvRHdt
  Status: Ok
  Log Messages:
    Program 4ZdKAmEkwZSxhi2bfG6oBw9XqSwUHbfKnFX92hmsEkRY invoke [1]
    Program log: Instruction: Initialize
    Program 4ZdKAmEkwZSxhi2bfG6oBw9XqSwUHbfKnFX92hmsEkRY consumed 378 of 200000 compute units
    Program 4ZdKAmEkwZSxhi2bfG6oBw9XqSwUHbfKnFX92hmsEkRY success
```
We can see that this uses more compute units, a little over double our first example (378 compared with 185). The transaction fee is still 5000 lamports because we still use one signature and pay no priority fee.

**Regardless of the compute units consumed, the transaction charged 5000 lamports or 0.000005 SOL.**

Back to compute unit. So, why would we want to optimize compute units since it does not affect fees paid for transactions?
+ First, this is only true for now, in the future Solana might conclude to raise the limit to be higher and would have to incentivize nodes to not treat these complex transactions any different than simple ones. This would mean considering compute unit consumed when calculating transaction fees.
+ Second, a smaller transaction is more likely to be included in a block if there is significant network activity competing for blockspace.
+ Third, it will make your program more composable with other programs. If another program calls your program, the transaction does not get extra compute limit. Other programs might not want to integrate with yours if your transaction uses too much compute, leaving little for the original program.

## Smaller integers can save compute units
The larger the value types used, the larger the compute unit consumed. It's best to use smaller types where applicable. Let's take the code example:
```rust
pub fn initialize(_ctx: Context<Initialize>) -> Result<()> {
    // Change i32 to u8, i64, or u64 and rerun the test after each change.
    let mut values: Vec<i32> = Vec::new();

    // Push the same six values for every type so the runs are comparable.
    values.push(1);
    values.push(1);
    values.push(1);
    values.push(1);
    values.push(1);
    values.push(1);

    // Keep the compiler from treating the vector as unused during the benchmark.
    std::hint::black_box(values.as_slice());

    Ok(())
}
```

As an exercise, run the test, then change the type from `Vec<i32>` to `Vec<u8>`, `Vec<i64>`, and `Vec<u64>`, rerunning the test each time. Observe the difference in compute usage.

Generating a program-derived address (PDA) on-chain using `find_program_address` may use more compute units because this method iterates over calls to `create_program_address` until it finds a PDA that's not on the ed25519 curve. To reduce the compute cost, store the canonical bump seed when you create the account and use it to verify the address on later calls. More on this is discussed in a later section as its out of scope for this section.


This is not an exhaustive list but a few points to give an idea of what makes a program more computationally intensive than another.

## What is eBPF?
Solana's bytecode is heavily derived from BPF. "eBPF" simply means "extended BPF." This section explains BPF in the context of Linux.

Solana VM as you'd expect does not understand Rust or C. Programs written in these languages are compiled down to eBPF (extended Berkeley Packet Filter).

In a nutshell, eBPF allows execution of arbitrary eBPF bytecode within the kernel (in a sandbox environment) when the kernel emits an event the eBPF bytecode subscribes to, example:
+ network: open/close a socket
+ disk: write/read
+ creation of a process
+ creation of a thread
+ CPU instruction invocation
+ supports up to 64 bits (that's why Solana has a max uint type of u64)

You can think of it as JavaScript but for the kernel. JavaScript performs actions on the browser when an event is emitted, eBPF does something very similar for when events are emitted within the kernel, e.g. when a syscall is executed.

This allows us to build programs for various use cases e.g. (based on events listed above):
+ network: To analyze routes and more
+ security: filtering traffic based on certain rules and reporting any bad/blocked traffic
+ tracing and profiling: collecting detailed execution flow from the userspace program to the kernel instructions
+ observability: report and analyze kernel activities

The program is only executed when we need it (i.e. when an event is emitted in the kernel). For example, say you want to get the name of a file and data written to it when it is written to, we listen/register/subscribe to the `vfs_write()` syscall event. Now, whenever that file is written to, we have that data at our disposal.

## Solana Bytecode Format (SBF)
Solana Bytecode Format(sBPF) is a variant of eBPF with certain changes and the one that stands out the most is the removal of the bytecode verifier. The bytecode verifier is present in eBPF to ensure that all possible execution paths are finite and safe to execute.

Solana handles this using compute unit limit . Having a compute meter that limits computational resources spent with a cap moves safety checks to the runtime and allows arbitrary memory access, indirect jumps, loops, and other interesting behaviours.

In a later tutorial, we will deep dive into a simple program and it's bytecode, tweak it, understand the different compute unit costs and learn exactly how Solana bytecode works and how to analyze it.

## Learn more with RareSkills
This tutorial is part of our [Solana course](https://www.rareskills.io/solana-tutorial).

*Originally Published February, 23, 2024*