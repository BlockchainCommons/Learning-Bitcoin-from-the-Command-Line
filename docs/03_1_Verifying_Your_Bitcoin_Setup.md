# 3.1: Verifying Your Bitcoin Setup

Before you start playing with Bitcoin, you should ensure that everything is set up correctly.

## Create Your Aliases

We suggest creating some aliases to make it easier to use Bitcoin.

You can do so by putting them in your `.bash_profile`, `.bashrc`, or `.profile`.

```sh
cat >> ~/.bash_profile <<EOF
alias btcdir="cd ~/.bitcoin/" #linux default bitcoind path
alias bc="bitcoin-cli"
alias bd="bitcoind"
alias btcinfo='bitcoin-cli getwalletinfo | egrep "\"balance\""; bitcoin-cli getnetworkinfo | egrep "\"version\"|connections"; bitcoin-cli getmininginfo | egrep "\"blocks\"|errors"'
EOF
```
After you enter these aliases you can either `source .bash_profile` to input them or just log out and back in.

Note that these aliases includes shortcuts for running `bitcoin-cli`, for running `bitcoind`, and for going to the Bitcoin directory. These aliases are mainly meant to make your life easier. We suggest you create other aliases to ease your use of frequent commands (and arguments) and to minimize errors. Aliases of this sort can be even more useful if you have a complex setup where you regularly run commands associated with Mainnet, with Testnet, with Signet, _and_ with Regtest, as explained further below.

With that said, use of these aliases in _this_ document might accidentally obscure the core lessons being taught about Bitcoin, so the only alias directly used here is `btcinfo` because it encapsulates  much longer and more complex command. Otherwise, we show the full commands; adjust for your own use as appropriate.

## Run Bitcoind

You'll begin your exploration of the Bitcoin network with the `bitcoin-cli` command. However, bitcoind _must_ be running to use bitcoin-cli, as bitcoin-cli sends JSON-RPC commands to the bitcoind. If you used our standard setup, bitcoind should already be up and running. You can double check by looking at the process table.

```sh
ps auxww | grep bitcoind

| standup     9963 24.0 51.0 6602300 2048564 ?     SLsl 10:37  40:08 /usr/local/bin/bitcoind -conf=/home/standup/.bitcoin/bitcoin.conf
```
If it's not running, you'll want to run `/usr/local/bin/bitcoind -daemon` by hand and also place it in your crontab.

## Verify Your Blocks

You should have the whole blockchain downloaded before you start playing. Just run the `bitcoin-cli getblockcount` alias to see if it's all loaded. 

```
bitcoin-cli getblockcount

| 295304
```
That tells you what's loaded; you'll then need to check that against an online service that tells you the current block height.

> 📖 ***What is Block Height?*** Block height is the the distance that a particular block is removed from the genesis block. The current block height is the block height of the newest block added to a blockchain.

You can do this by looking at a blocknet explorer, such as [the
Mempool Signet explorer](https://mempool.space/signet). Does its most
recent number match your `getblockcount`? If so, you're up to date.

If you'd like an alias to look at everything at once, the following currently works for Signet, but may disappear at some time in the future since it depends on a third-party remote API:

```sh
echo "alias btcblock='echo \$(bitcoin-cli -signet getblockcount)/\$(curl -s https://blockstream.info/signet/api/blocks/tip/height)'" >> .bash_profile
source .bash_profile 
btcblock

| 295304/295304
```

> 🔗 **SIGNET vs MAINNET:** Remember that this tutorial generally
assumes that you are using signet. If you're using the mainnet
instead, you can retrieve the current block height with: `curl -s
https://blockchain.info/q/getblockcount`. You can replace the latter
half of the `btcblock` alias (between `/\$(` and `)'"`) with that.

If you're not up-to-date, but your `getblockcount` is increasing, no
problem. Total download time can take from 15 minutes to several
hours, depending on your setup.

## Optional: Know Your Server Types

> 🔗 **SIGNET vs MAINNET:** When you set up your node, you choose to
create it as either a Mainnet, Testnet, Signet, or Regtest
node. Though this document presumes a Signet setup, it's worth
understanding how you might access and use the other setup types —
even all on the same machine! But, if you're a first-time user, skip
on past this, as it's not necessary for a basic setup.

Your Bitcoin setup is mainly controlled through the
~/.bitcoin/bitcoin.conf file.  If you're running signet, it probably
contains this line:

```
signet=1
```
If you're running testnet, it probably contains this line:
```
testnet=1
```
If you're running regtest, it probably contains this line:
```
regtest=1
```

> ⚠️🍎 **Other OSes May Vary.** Note that the location of files will
vary on OSes other than the Debian that is suggested as the
standard. For the Data directory, see [this Wiki
page](https://en.bitcoin.it/wiki/Data_directory#Default_Location), but
be aware that other locations may vary as well.

If you want to run several different sorts of nodes simultaneously,
you should instead leave the signet (or testnet or regtest) flag out
of your configuration file. You can then choose whether you're using
the mainnet, the signet, the testnet, or your regtest every time you
run bitcoind or bitcoin-cli.

Here's a set of aliases that would make that easier by creating a specific alias for starting and stopping the bitcoind, for going to the bitcoin directory, and for running bitcoin-cli, for each of the mainnet (which has no extra flags), the signet (which is -signet), the testnet (which is -testnet), or your regtest (which is -regtest).

```sh
cat >> ~/.bash_profile <<EOF
alias bcstart="bitcoind -daemon"
alias bsstart="bitcoind -signet -daemon"
alias btstart="bitcoind -testnet -daemon"
alias brstart="bitcoind -regtest -daemon"

alias bcstop="bitcoin-cli stop"
alias bsstop="bitcoin-cli -signet stop"
alias btstop="bitcoin-cli -testnet stop"
alias brstop="bitcoin-cli -regtest stop"

alias bcdir="cd ~/.bitcoin/" #linux default bitcoin path
alias bsdir="cd ~/.bitcoin/signet" #linux default bitcoin signet path
alias btdir="cd ~/.bitcoin/testnet" #linux default bitcoin testnet path
alias brdir="cd ~/.bitcoin/regtest" #linux default bitcoin regtest path

alias bc="bitcoin-cli"
alias bs="bitcoin-cli -signet"
alias bt="bitcoin-cli -testnet"
alias br="bitcoin-cli -regtest"
EOF
```

For even more complexity, you could have each of your 'start' aliases
use the -conf flag to load configuration from a different file. This
goes far beyond the scope of this tutorial, but we offer it as a
starting point for when your explorations of Bitcoin reaches the next
level.

## Summary: Verifying Your Bitcoin Setup

Before you start playing with bitcoin, you should make sure that your
aliases are set up, your `bitcoind` is running, and your blocks are
downloaded. You may also want to set up some access to alternative
Bitcoin setups if you're an advanced user.

## What's Next?

Continue "Preparing Your Bitcoin Wallet" with [§3.2: Knowing Your Bitcoin Setup](03_2_Knowing_Your_Bitcoin_Setup.md).
