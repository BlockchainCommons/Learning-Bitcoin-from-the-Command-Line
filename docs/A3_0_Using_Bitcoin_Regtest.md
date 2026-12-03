# Appendix III: Using Bitcoin Regtest 

The majority of this course presumes that you will either use the
Mainnet, Signet, or Testnet. However, those aren't the only
choices. While developing Bitcoin applications, you might want to keep
your applications isolated from these public blockchains. To do so,
you can create a blockchain from scratch using the Regtest, which has
one other major advantage over Signet and Testnet: you choose when to
create new blocks, so you have complete control over the environment.

## Start Bitcoind on Regtest

After [setting up your Bitcoin-Core
VPS](02_0_Setting_Up_a_Bitcoin-Core_VPS.md) or [compiling from
source](A2_0_Compiling_Bitcoin_from_Source.md), you are now able to
use regtest. To start your `bitcoind` on regtest and create a private
Blockchain, use the following command:

```sh
bitcoind -regtest -daemon -fallbackfee=1.0 -maxtxfee=1.1
```

The arguments `-fallbackfee=1.0 -maxtxfee=1.1` will prevent the `Fee
estimation failed. Fallbackfee is disabled` error.  (On regtest,
usually there are not enough transactions so bitcoind cannot give a
reliable estimate and, without it, the wallet will not create
transactions unless it is explicitly set the fee. They're set
arbitrarily high here for ease of use.)

## Generate Regtest Wallet

Before generating blocks, it is necessary to create a wallet.

```sh
bitcoin-cli -regtest -named createwallet wallet_name="regtest_desc_wallet"

| {
|   "name": "regtest_desc_wallet",
|   "warnings": [
|     "-fallbackfee is set very high! This is the transaction fee you may pay when fee estimates are not available.",
|     "-maxtxfee is set very high! Fees this large could be paid on a single transaction."
|   ]
| }
```

> ⚠️ **Mind Your Flags!** Note that you must add the `-regtest`
argument after each `bitcoin-cli` command to correctly access your
Regtest environment. If you prefer, you can include a `regtest=1`
command in your `~/.bitcoin/bitcoin.conf` file.

## Generate Blocks

You can generate (mine) new blocks on a regtest chain using the RPC
method `generate` with an argument for how many blocks to generate. It
only makes sense to use this method on regtest; due to the high
difficulty it's very unlikely that it will yield new blocks on the
mainnet, signet, or testnet:

```
bitcoin-cli -regtest -generate 101

| [
|   "57f17afccf28b9296048b6370312678b6d8e48dc3a7b4ef7681d18ed3d91c122",
|   "631ff7b8135ce633c774828be3b8505726459eb65c339aab981b10363befe5a7",
|   ...
|   "1162dbfe025c7da94ee1128dc26d518a94508f532c19edc0de6bc673a909d02c",
|   "20cb2e815c3d42d6a117a204a0b5e726ab641c826e441b5b3417aca33f2aba48"
| ]
```

Because a block must have 100 confirmations before that reward can be
spent, you generate 101 blocks, providing access to the coinbase
transaction from block #1. Because this is a new blockchain using
Bitcoin’s default rules, the first blocks pay a block reward of 50
bitcoins. Unlike mainnet, in regtest mode only the first 150 blocks
pay a reward of 50 bitcoins. The reward halves after 150 blocks, so it
pays 25, 12.5, and so on...

The output is the block hash of every block generated.

> 📖 ***What is a coinbase transaction?*** A coinbase is the inputless
transaction created when a new block is mined and given to the
miner. It's how new bitcoins enter the ecosystem. The value of
coinbase transactions decay over time. On the mainnet, it halves every
210,000 blocks and ends entirely with the 6,929,999th block, which is
currently predicted for the 22nd century. As of May 2020, the coinbase
reward is 6.25 BTC.

### Verify Your Balance

After mining blocks and getting the rewards, you can verify the balance on your wallet:

```sh
bitcoin-cli -regtest getbalance

| 50.00000000
```

## Use the Regtest

Now you should be able to use this balance for any type of interaction
on your private Blockchain, such as sending Bitcoin transactions
according to [Chapter 5](05_0_Sending_Bitcoin_Transactions.md).

It is important to note that for any transactions to complete, you will have to generate (mine) new blocks, so that the transactions can be included.

For example, to create a transaction and include it in a block, you should first use the `sendtoaddress` command:

```sh
bitcoin-cli -regtest sendtoaddress [address] 15.1

| f5bd35be0fd52e471a5d33c5d328c9eb99d693c6066e0532681db5c687147647
```

The output is the transaction hash included in the blockchain. You can verify the details using the `gettransaction`:

```sh
bitcoin-cli -regtest gettransaction f5bd35be0fd52e471a5d33c5d328c9eb99d693c6066e0532681db5c687147647c

| {
|   "amount": 0.00000000,
|   "fee": -0.14100000,
|   "confirmations": 0,
|   "trusted": true,
|   "txid": "f5bd35be0fd52e471a5d33c5d328c9eb99d693c6066e0532681db5c687147647",
|   "wtxid": "f25c30d3c51c4f0a0c117b79d87bcf9ba27c6862c5cc2910e4e2502bfb52c506",
|   "alternate_wtxids": [
|   ],
|   "walletconflicts": [
|   ],
|   "mempoolconflicts": [
|   ],
|   "time": 1796329548,
|   "timereceived": 1796329548,
|   "details": [
|     {
|       "address": "bcrt1qzqw3qkfnxxartly9nmrwms4hweyuvqw6v3p7gx",
|       "category": "send",
|       "amount": -15.10000000,
|       "label": "",
|       "vout": 0,
|       "fee": -0.14100000,
|       "abandoned": false
|     },
|     {
|       "address": "bcrt1qzqw3qkfnxxartly9nmrwms4hweyuvqw6v3p7gx",
|       "parent_descs": [
|         "wpkh([f32b94b3/84h/1h/0h]tpubDDncYUqKAX33cJCkSJTiCRiiksa3Pu8T93GMFGRza1pB8uQc8jS1PcZLnNfafiRwzowXuktVVGRhBw6LV4s7SThe72A4Wmri9Sn9UGspE6e/0/*)#8dthnpaj"
|       ],
|       "category": "receive",
|       "amount": 15.10000000,
|       "label": "",
|       "vout": 0,
|       "abandoned": false
|     }
|   ],
|   "hex": "020000000001019f0ca8f9bf597d9fc709f5b6a00e03ef60c3a5d72357ffc11a33bf5520e6b81f0000000000fdffffff0280c5005a00000000160014101d10593331ba35fc859ec6edc2b77649c601da60062ecf000000001600149eac0f2646dd0af04e93839912ea99fee69d7dcb0247304402200b3f9baf73c8dbe856d4f5c2fc38d2dfb8cacb172e3fb31396ca72cc3033098e022027b3d7d1f82d093f29a0367bf662bf083a5bdd3dd120039e8806c9072a025bed012103b11d66a78434223b5db3332b4f80e2862065c1b1e115d031118629750dd3d09d65000000",
|   "lastprocessedblock": {
|     "hash": "57692790a87ccbc4492218522e16c0e4c2f24725c2e963a338f986c70c0289cf",
|     "height": 101
|   }
| }
```

However, you must now finalize it by creating blocks on the
blockchain.  Most applications require six block confirmations to
consider the transaction as irreversible. If that is your case, you
can mine additional six blocks into your regtest chain:

```sh
bitcoin-cli -regtest -generate 6

| {
|   "address": "bcrt1ql5z34l2zaf6d79fuk7xrhd5mhekq8h2wphmezz",
|   "blocks": [
|     "702a0740eddaa81ccb4aedaa78a22b16085a3d55cd4a84eb9ad783e59671c4ee",
|     "563530ac89e4255ee393121432c715b8a9f0fe9554290575050376814393a04e",
|     "19a2f5702ff510da735fa684cfb9d2baaa0b2fa9e0488a6280b2ffbf8282f81c",
|     "308ec9ae9a110173775b498b2f879aeff15ccaaeacc7d41c8510ee190c1f6900",
|     "19a9d77c1d7991cb4b4ed3f71365a25217ae0cc465608d0d434537f20379d7ba",
|     "0ccd0e62f049c5cd0e7bb61340b39ba6e52137d3c652a6db9953db50bab8262c"
|   ]
}
```
### Reset the Regtest Blockchain

If you wish, you can later restart your Regtest with a new blockchain. 

Regtest wallets and blockchain state (chainstate) are saved in the
regtest subdirectory of the Bitcoin configuration directory:

```sh
ls ~/.bitcoin

| anchors.dat  banlist.json  blocks  chainstate  debug.log  fees  mempool.dat  peers.dat  regtest  settings.json  wallets
```

To start a brand new Blockchain using regtest, all you have to do is delete the `regtest` folder and restart the Bitcoind:
```
bitcoin-cli -regtest getblockcount

| 107

rm -rf ~/.bitcoin/regtest/
ps auxww | grep -i bitcoind

| test       18469  0.5  0.7 2399124 60972 ?       Ssl  20:10   0:05 bitcoin/build/bin/bitcoind -regtest -daemon -fallbackfee=1.0 -maxtxfee=1.1
| test       18866  0.0  0.0   6520  2316 pts/0    S+   20:29   0:00 grep -i bitcoind

kill 18469
bitcoin/build/bin/bitcoind -regtest -daemon -fallbackfee=1.0 -maxtxfee=1.1

| Bitcoin Core starting

bitcoin-cli -regtest getblockcount

| 0
```

## Summary: Using Bitcoin Regtest

A regtest environment for Bitcoin works just like any other testing
environment such as signet or testnet, except for the fact that you
have the ability to easily and quickly generate blocks.

> 🔥 ***What is the power of regtest?*** The biggest power of regtest
is that you can quickly mine blocks, allowing you to rush the
blockchain along, to test transactions, timelocks, and other features
that you'd otherwise have to sit around and wait on. However, the
other power is that you can run it privately, without connecting to a
public blockchain, allowing you to test our proprietary ideas before
releasing them into the world.

## What's Next?

If you visited this Appendix while working on some other part of the
course, you should get back there.

But otherwise, you've reached the end! Other people who have worked
their way through this course have become professional Bitcoin
developers and engineers, including some of whom have contributed to
[Blockchain Commons](https://www.blockchaincommons.com/). We encourage
you to do the same! Just get out there are start working on some of
your own Bitcoin code with what you learned.
