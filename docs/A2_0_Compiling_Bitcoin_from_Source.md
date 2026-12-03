# Appendix II: Compiling Bitcoin from Source

This course presumes that you will use a script to create a Bitcoin
environment, either using Bitcoin Standup for Linode per
[§2.1](02_1_Setting_Up_a_Bitcoin-Core_VPS_with_StackScript.md), or via
some other means per
[§2.2](02_2_Setting_Up_Bitcoin_Core_Other.md). However, you may prefer
to compile Bitcoin by hand.

This has the following benefits:

1. You will always be up-to-date with the latest release. Caveat:
   Being always updated is not necessary for Bitcoin Core since the
   software is always backwards compatible, meaning an old version of
   Bitcoin Core will still be able to participate in the Bitcoin
   network, though you may not have the latest features. You should
   always check the features of a new release before updating.
2. You won't need to depend on pre-compiled Bitcoin Core
   binaries. This requires less trust. Even though the maintainers of
   Bitcoin Core do a great job of maintaining the integrity of the
   code, a pre-compiled binary is a few steps removed from source
   code. When you compile from the source code, the code can be
   inspected before compilation.
3. You can customize the build, doing things such as disabling the
   wallet or the GUI.

## Prepare your Environment

This tutorial uses Debian 13 OS on an amd64 architecture (64-bit
computers), which should be your default setup at Linode, but you can
use this tutorial on any Debian based system (e.g. Ubuntu, Mint,
etc.). For other Linux systems, you can adapt the following steps with
the package manager for that system.

This tutorial presumes you are working from a normal user account (which you always should).
If your user is not in the sudoers list then do the following as root:

```sh
usermod -aG sudo <username>
```

## Install Bitcoin

### Step 1: Update Your System

First, update the system:

```sh
sudo apt-get update
```

### Step 2: Install Git and Dependencies

Install `git`, which will allow you to download the source code, and
`build-essential`, which compiles the code. The `-y` flag says to not
ask installation questions.

```sh
sudo apt-get install git build-essential -y
```

Afterward, install remaining dependencies:

```sh
sudo apt-get install libtool autotools-dev automake pkg-config bsdmainutils python3 libssl-dev libevent-dev libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-test-dev libboost-thread-dev libminiupnpc-dev libzmq3-dev libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler ccache cmake curl make patch -y
```

### Step 3: Download the Source Code

Once the dependencies are installed, download the repository (repo)
containing the Bitcoin source code from Github:

```sh
cd ~
git clone https://github.com/bitcoin/bitcoin.git
```

Check the contents of the repo:

```sh
ls bitcoin
```
It should approximately match the following contents:

![](/images/A2_git.png)

### Step 4: Create Dependencies for Supporting Wallet

By default, Bitcoin Core does not compile with the MySQL package
needed to support a wallet. To reconfigure this dependency:

```sh
cd bitcoin
make -C depends NO_QT=1 NO_NATPMP=1 NO_UPNP=1 NO_ZMQ=1 NO_USDT=1
```

On a Linode, you should see the following line:

```sh
| To build Bitcoin Core with these packages, pass '--toolchain /home/test/bitcoin/depends/x86_64-pc-linux-gnu/toolchain.cmake' to the first CMake invocation.
```

It may vary slightly on different computers. Record the `'--toolchain /.../...'` information whatever it is.

### Step 5: Compile Bitcoin Core

It is recommended that you compile from a tagged branch, which is more stable, unless you want to try the bleeding edge of bitcoin development. Run the following command to get the list of tags, ordered from the most recent:

```sh
git tag -n | sort -V
```

Then choose a tag such as `v32.1`. (It should usually be the most recently
released version.)

```
git checkout <TAG>
```

Next you need to configure your setup:

```sh
cmake -B build --toolchain <TOOLCHAIN>
```

For example, if you're on a Linode system, this might be:

```sh
cmake -B build --toolchain /home/test/bitcoin/depends/x86_64-pc-linux-gnu/toolchain.cmake
```

You're now ready to compile:

```sh
cmake --build build
```

### Step 6: Test the Build

You can run the unit tests with:

```sh
ctest --test-dir build
```

There are a lot of them (376 as of this writing)! Everything should
note that it `Passed` (possibly with some `Skipped` thrown in for good
measure).

You final result should be something like this:

```sh
100% tests passed, 0 tests failed out of 376

Label Time Summary:
secp256k1_exhaustive        =  11.36 sec*proc (1 test)
secp256k1_noverify_tests    =  27.62 sec*proc (109 tests)
secp256k1_tests             =  63.47 sec*proc (109 tests)

Total Test time (real) = 204.66 sec

The following tests did not run:
	312 - script_assets_tests (Skipped)
```

### Step 7: Run or Install Bitcoin Core

At this point, you can start `bitcoind`:
```
build/bin/bitcoind -daemon
```

You will similarly find `bitcoin-cli` in the `build/bin` directory,
while your `.bitcoin` directory will as usual be created at
`~/.bitcoin`. You're now ready to head out to [Chapter
3](03_0_Preparing_Your_Bitcoin_Wallet.md) and start working with Bitcoin,
but be aware that things will be setup slightly differently, and that
you'll need to start off by creating a `bitcoin.conf` that meets your
needs.

## Finalize Your System

By compiling Bitcoin from source, you've increased the trustlessness
of your setup. However, you're far short of all the additional
security provided by a Bitcoin Standup setup. To resolve this, you may
want to walk through the entire [Linode
Stackscript](https://github.com/BlockchainCommons/Bitcoin-Standup-Scripts/blob/master/Scripts/LinodeStandUp.sh)
and step-by-step run all the commands. The only place you need to be
careful is in Step 6, which installs Bitcoin. Skip just past where
you've verified your binaries, and continue from there.

## Summary: Compiling Bitcoin from Source

If you wanted the increased security of installing Bitcoin from
source, you should now have that. Hopefully, you've also gone through
the Linode Stackscript to set up a more secure server.

## What's Next?

If you were in the process of creating a Bitcoin node for use in this
course, you should continue on with [Chapter 3: Preparing Your
Bitcoin Wallet](03_0_Preparing_Your_Bitcoin_Wallet.md)

If you are reading through the appendices, continue with [Appendix
III: Using Bitcoin Regtest](A3_0_Using_Bitcoin_Regtest.md).

