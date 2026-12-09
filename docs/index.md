# Learning Bitcoin from the Command Line 3.0
### _by Christopher Allen and Shannon Appelcline_
#### A [Blockchain Commons Course](https://developer.blockchaincommons.com/courses/)

![](https://www.blockchaincommons.com/images/projects/lbtc-screen.png)

<i>This work is currently current through Bitcoin Core 32.1 in December 2026.</i>

<div style="float: right">
  <p>
    <a href="https://developer.blockchaincommons.com/resources/">
      <img src="https://developer.blockchaincommons.com/assets/badges/cat-resources.png" width=150px>
    </a>
  </p>
  <p>
    <a href=".">
      <img src="https://developer.blockchaincommons.com/assets/badges/learning-bitcoin.png" width=150px>
    </a>
  </p>
</div>


## Part One: Preparing for Bitcoin

* [**1.0: Introduction to Programming with Bitcoin Core and Lightning**](01_0_Introduction.md)
    * [Interlude: Introducing Bitcoin](01_1_Introducing_Bitcoin.md)
* [**2.0: Setting Up a Bitcoin-Core VPS**](02_0_Setting_Up_a_Bitcoin-Core_VPS.md)
    * [2.1: Setting Up a Bitcoin-Core VPS with Bitcoin Standup](02_1_Setting_Up_a_Bitcoin-Core_VPS_with_StackScript.md)
    * [2.2: Setting Up a Bitcoin-Core Machine via Other Means](02_2_Setting_Up_Bitcoin_Core_Other.md)

## Part Two: Sending Transactions

* [**3.0: Preparing Your Bitcoin Wallet**](03_0_Preparing_Your_Bitcoin_Wallet.md)
    * [3.1: Verifying Your Bitcoin Setup](03_1_Verifying_Your_Bitcoin_Setup.md)
    * [3.2: Knowing Your Bitcoin Setup](03_2_Knowing_Your_Bitcoin_Setup.md)
    * [3.3: Setting Up Your Wallet](03_3_Setting_Up_Your_Wallet.md) 
    * [3.4: Understanding the Descriptor Wallet](03_4_Understanding_the_Descriptor_Wallet.md)
* [**4.0: Preparing Your Bitcoin Addresses**](04_0_Preparing_Your_Bitcoin_Addresses.md)
    * [4.1: Understanding the Address](04_1_Understanding_the_Address.md)
    * [4.2: Integrating Addresses and Descriptors](04_2_Integrating_Addresses_Descriptors.md)
    * [4.3: Creating QR Codes for Addresses](04_3_Creating_QR_Codes_for_Addresses.md)
    * [4.4: Receiving a Transaction](04_4_Receiving_a_Transaction.md)
        * [Interlude: Using Command-Line Variables](04_4a_Interlude_Using_Command-Line_Variables.md)
* [**5.0: Sending Bitcoin Transactions**](05_0_Sending_Bitcoin_Transactions.md) 
    * [5.1: Sending Coins the Easy Way](05_1_Sending_Coins_The_Easy_Way.md) 
    * [5.2: Creating a Raw Transaction](05_2_Creating_a_Raw_Transaction.md) 
        * [Interlude: Using JQ](05_2a_Interlude_Using_JQ.md) 
    * [5.3: Creating a Raw Transaction with Named Arguments](05_3_Creating_a_Raw_Transaction_with_Named_Arguments.md)
    * [5.4: Sending Coins with Raw Transactions](05_4_Sending_Coins_with_a_Raw_Transaction.md)
        * [Interlude: Using Curl](05_4a_Interlude_Using_Curl.md)
    * [5.5: Sending Coins with Automated Raw Transactions](05_5_Sending_Coins_with_Automated_Raw_Transactions.md)
    * [5.6: Sending Other Types of Transactions](05_6_Sending_Coins_to_Other_Addresses.md) 
* [**6.0: Controlling Bitcoin Transactions**](06_0_Controlling_Bitcoin_Transactions.md)
    * [6.1 Watching for Stuck Transactions](06_1_Watching_for_Stuck_Transactions.md)
    * [6.2: Resending a Transaction with RBF](06_2_Resending_a_Transaction_with_RBF.md)
    * [6.3: Funding a Transaction with CPFP](06_3_Funding_a_Transaction_with_CPFP.md)

## Part Three: Expanding Bitcoin

* [**7.0: Expanding Bitcoin Transactions with Multisigs**](07_0_Expanding_Bitcoin_Transactions_Multisigs.md)
    * [7.1: Creating a Multisig with Public Keys](07_1_Creating_Multisig_Public_Keys.md)
    * [7.2: Creating a Multisig with Descriptors](07_2_Creating_Multisig_Descriptors.md)
    * [7.3: Spending a Transaction with a Multisig](07_3_Spending_a_Transaction_to_a_Multisig.md)
* [**8.0: Expanding Bitcoin Transactions with PSBTs**](08_0_Expanding_Bitcoin_Transactions_PSBTs.md)
    * [8.1: Spending a Multisig with a PSBT](08_1_Spending_a_Multisig_with_a_PSBT.md)
    * [8.2: Understanding the PSBT](08_2_Understanding_the_PSBT.md)
    * [8.3: Using a Partially Signed Bitcoin Transaction](08_3_Using_a_Partially_Signed_Bitcoin_Transaction.md)
    * [8.4: Creating Animated QR Codes](08_4_Creating_Animated_QR_Codes.md)
* [**9.0: Expanding Bitcoin Transactions in Other Ways**](09_0_Expanding_Bitcoin_Transactions_Other.md)
    * [9.1: Sending a Transaction with a Locktime](09_1_Sending_a_Transaction_with_a_Locktime.md)
    * [9.2: Sending a Transaction with Data](09_2_Sending_a_Transaction_with_Data.md)

## Part Four: Exploring the Ecosystem

* [**10.0: Working with Bitcoin Secrets**](10_0_Working_with_Secrets.md )
    * [10.1: Creating Secrets from the Command Line](10_1_Creating_Secrets_from_the_Command_Line.md)
    * [10.2: Converting Secrets with Keytool](10_2_Converting_Secrets_with_Keytool.md)
    * [10.3: Importing Secrets to Bitcoin Core](10_3_Importing_Secrets_to_Bitcoin_Core.md)
    * [10.4: Exporting Secrets from Bitcoin Core](10_4_Exporting_Secrets_from_Bitcoin_Core.md)
    * [10.5: Storing Secrets with Envelope](10_5_Storing_Secrets_with_Envelope.md)

## Part Five: Scripting with Bitcoin

* [**11.0: Introducing Bitcoin Scripts**](11_0_Introducing_Bitcoin_Scripts.md)
    * [11.1: Understanding the Foundation of Transactions](11_1_Understanding_the_Foundation_of_Transactions.md)
    * [11.2: Running a Bitcoin Script](11_2_Running_a_Bitcoin_Script.md)
    * [11.3: Testing a Bitcoin Script](11_3_Testing_a_Bitcoin_Script.md)
    * [11.4: Scripting a P2PKH](11_4_Scripting_a_P2PKH.md)
    * [11.5: Scripting a P2WPKH](11_5_Scripting_a_P2WPKH.md)
* [**12.0: Embedding Bitcoin Scripts in P2SH & P2SH Transactions**](12_0_Embedding_Bitcoin_Scripts_in_P2WSH_Transactions.md)
    * [12.1: Understanding the Foundation of P2SH & P2WSH](12_1_Understanding_the_Foundation_of_P2WSH.md)
    * [12.2: Building the Structure of P2SH & P2WSH](12_2_Building_the_Structure_of_P2WSH.md)  
    * [12.3: Running a Bitcoin Script with P2SH or P2WSH](12_3_Running_a_Bitcoin_Script_with_P2WSH.md)
    * [12.4: Scripting a Multisig](12_4_Scripting_a_Multisig.md)
    * [12.5: Spending a P2SH or P2WSH Transaction](12_5_Spending_a_P2WSH_Transaction.md)
* [**13.0: Empowering Timelock with Bitcoin Scripts**](13_0_Empowering_Timelock_with_Bitcoin_Scripts.md)    
    * [13.1: Understanding Timelock Options](13_1_Understanding_Timelock_Options.md)
    * [13.2: Using CLTV in Scripts](13_2_Using_CLTV_in_Scripts.md)
    * [13.3: Using CSV in Scripts](13_3_Using_CSV_in_Scripts.md)
* [**14.0: Expanding Bitcoin Scripts**](14_0_Expanding_Bitcoin_Scripts.md)
    * [14.1: Using Script Conditionals](14_1_Using_Script_Conditionals.md)
    * [14.2: Using Other Script Commands](14_2_Using_Other_Script_Commands.md)
* [**15.0: Designing Real Bitcoin Scripts**](15_0_Designing_Real_Bitcoin_Scripts.md)
    * [15.1: Writing Puzzles Scripts](15_1_Writing_Puzzle_Scripts.md)
    * [15.2: Writing Complex Multisig Scripts](15_2_Writing_Complex_Multisig_Scripts.md)
    * [15.3: Empowering Bitcoin with Scripts](15_3_Empowering_Bitcoin_with_Scripts.md)
* [**16.0: Using Miniscript**](16_0_Using_Miniscript.md)
    * [16.1: Understanding Miniscript](16_1_Understanding_Miniscript.md)
    * [16.2: Converting Miniscript](16_2_Converting_Miniscript.md)
    * [16.3: Using Miniscript with Descriptors](16_3_Using_Miniscript_with_Descriptors.md)
    * [16.4: Using Bitcoin Dev Kit (BDK)](16_4_Using_BDK.md)

## Part Six: Using Taproot

* [**17.0: Introducing Taproot**](17_0_Introducing_Taproot.md)
    * [17.1: Breaking Down Taproot](17_1_Breaking_Down_Taproot.md)
    * [17.2: Updating to Taproot](17_2_Updating_to_Taproot.md)
* [**18.0: Using Schnorr**](18_0_Using_Schnorr.md)
    * [18.1: Understanding Schnorr](18_1_Understanding_Schorr.md)
    * [18.2: Creating Taproot Addresses](18_2_Creating_Taproot_Addresses.md)
    * [18.3: Four: Using Bitcoin with MuSig2](18_3_Using_Bitcoin_With_MuSig2.md)
    * [18.4: Using Bitcoin with FROST](18_4_Using_Bitcoin_With_FROST.md)
* [**19.0: Understanding Tapscript**](19_0_Using_Tapscript.md)
    * [19.1: Understanding MAST](19_1_Understanding_MAST.md)
    * [19.2: Designing Tapscripts](19_2_Designing_Tapscripts.md)
    * [19.3: Creating a Taproot Multisig](19_3_Creating_a_Taproot_Multisig.md)

## Part Seven: Improving Privacy

* [**20.0: Using Tor**](20_0_Using_Tor.md)
    * [20.1: Verifying Your Tor Setup](20_1_Verifying_Your_Tor_Setup.md)
    * [20.2: Changing Your Bitcoin Hidden Services](20_2_Changing_Your_Bitcoin_Hidden_Services.md)
    * [20.3: Adding SSH Hidden Services](20_3_Adding_SSH_Hidden_Services.md)
* [**21.0: Using i2p**](21_0_Using_i2p.md)
    * [21.1: Running Bitcoin as an i2p Service](21_1_i2p_service.md)

## Appendices

* [**Appendix I: Understanding Bitcoin Standup**](A1_0_Understanding_Bitcoin_Standup.md)
* [**Appendix II: Compiling Bitcoin from Source**](A2_0_Compiling_Bitcoin_from_Source.md)
* [**Appendix III: Using Bitcoin Regtest**](A3_0_Using_Bitcoin_Regtest.md)

_Information on work done in updating to LBTCftCL v3.0 can be found on the repo at [TODO-30.md](https://github.com/BlockchainCommons/Learning-Bitcoin-from-the-Command-Line/blob/master/TODO-30.md)._

## Deprecated Content

Past versions of the course have content that was deprecated in v3 of
the course, which brought it back to its central core of "Learning
Bitcoin from the Command Line". This deprecated content includes a
section on HWI, a few chapters on lightning and a few chapters on
programming.

This material can be found at our deprecated table of contents, but it
has not been updated.

* [**Deprecated Content Table of Contents**](https://github.com/BlockchainCommons/Learning-Bitcoin-from-the-Command-Line/blob/master/archives)

---

> _Learning Bitcoin v1.0 was created in part under the sponsorship of [Blockstream](https://blockstream.com/). Learning Bitcoin v2.0 was self-funded by [Blockchain Commons](https://www.blockchaincommons.com/). Learning Bitcoin v3.0 was funded by a grant from [HRF](https://hrf.org/) and addition support from [Digital Contract Design](https://contract.design/)._

---
