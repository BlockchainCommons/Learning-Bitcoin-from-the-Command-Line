# Deprecated Content for Learning Bitcoin from the Command Line

The following content was written for previous versions of Learning
Bitcoin from the Command Line but has been excluded from the current
version for a variety of reasons.

We still offer it as a potentially useful resource, but it is at least
5 years out of date and may no longer be accurate.

## Learning Bitcoin from the Command Line

This section discussed how to use the "HWI" interface to integrate
with a hardware wallet. It was removed because it veered away from the
core course by requiring setup on a local machine and also because we
weren't ready to support any of the hardware wallets that supported
HWI at the time of writing.

* [**Integrating with Hardware Wallets**](XX_X_Integrating_with_Hardware_Wallets.md)

## Learning Lightning from the Command Line

This is a sub-course on Lightning that was removed solely because it
moved away from the core Bitcoin material.
fg

* [**L0: Introducing Lighting**](lightning/L0_0_Introducing_Lightning.md)
* [**L1: Understanding Your Lightning Setup**](lightning/L1_0_Understanding_Your_Lightning_Setup.md)
   * [L1.1: Verifying Your Lightning Setup](lightning/L1_1_Verifying_Your_Lightning_Setup.md)
   * [L1.2: Knowing Your Lightning Setup](lightning/L1_2_Knowing_Your_lightning_Setup.md)
   * [Interlude: Accessing a Second Lightning Node](lightning/L1_2a_Interlude_Accessing_a_Second_Lightning_Node.md)
   * [L1.3: Setting Up a Channel](lightning/L1_3_Setting_Up_a_Channel.md)
* [**L2: Using Lightning**](lightning/L2_0_Using_Lightning.md)
   * [L2.1: Generating a Payment Request](lightning/L2_1_Generate_a_Payment_Request.md)
   * [L2.2: Paying an Invoice](lightning/L2_2_Paying_a_Invoice.md)
   * [L2.3: Closing a Channel](lightning/L2_3_Closing_a_Channel.md)
   * [L2.4: Lightning Network Review](lightning/L2_4_Lightning_Network_Review.md)

Interest in Lightning has decreased a bit since fees dropped from
sky-high rates, but we still think this is important material. We just
think it needs its own course. This is our current outline for an
updated, standalone Learning Lightning from the Command Line course:

* [**Learning Lightning from the Command Line Outline**](lightning/TODO.md)

If you are interested in funding this, [let us know](mailto:team@blockchaincommons.com)

## Learning Bitcoin from Programming

Finally, the previous version of the course ended with a few chaptesr
demonstrating coding for Bitcoin. Unfortunately, these libraries tend
to fall out of use very fast, and so maintaining them proved extremely
difficult. Some of these may still work, but many may have been passed
by.

* [**P1: Talking to Bitcoind**](software/P1_0_Talking_to_Bitcoind.md)
   * [P1.1: Accessing Bitcoind with C](software/P1_1_Accessing_Bitcoind_with_C.md)
   * [P1.2: Programming Bitcoind with C](software/P1_2_Programming_Bitcoind_with_C.md)
   * [P1.3: Receiving Bitcoind Notifications iwth C](software/P1_3_Receiving_Bitcoind_Notifications_with_C.md)
* [**P2: Programming with Libwally**](software/P2_0_Programming_with_Libwally.md)
   * [P2.1: Setting Up Libwally](software/P2_1_Setting_Up_Libwally.md)
   * [P2.2: Using BIP39 in Libwally](software/P2_2_Using_BIP39_in_Libwally.md)
   * [P2.3: Using BIP32 in Libwally](software/P2_3_Using_BIP32_in_Libwally.md)
   * [P2.4: Using PSBTs in Libwally](software/P2_4_Using_PSBTs_in_Libwally.md)
   * [P2.5: Using Scripts in Libwally](software/P2_5_Using_Scripts_in_Libwally.md)
   * [P2.6: Using Other Functions in Libwally](software/P2_6_Using_Other_Functions_in_Libwally.md)
   * [P2.7: Integrating Libwally and Bitcoin-CLI](software/P2_7_Integrating_Libwally_and_Bitcoin-CLI.md)
* [**P3: Talking to Bitcoind with Other Languages**](software/P3_0_Talking_to_Bitcoind_Other.md)
   * [P3.1: Accessing Bitcoind with Go](software/P3_1_Accessing_Bitcoind_with_Go.md)
   * [P3.2: Accessing Bitcoind with Java](software/P3_2_Accessing_Bitcoind_with_Java.md)
   * [P3.3: Accessing Bitcoind with NodeJS](software/P3_3_Accessing_Bitcoind_with_NodeJS.md)
   * [P3.4: Accessing Bitcoind with Python](software/P3_4_Accessing_Bitcoind_with_Python.md)
   * [P3.5: Accessing Bitcoind with Rust](software/P3_5_Accessing_Bitcoind_with_Rust.md)
   * [P3.6: Accessing Bitcoind with Swift](software/P3_6_Accessing_Bitcoind_with_Swift.md)

We have no current plans to revive this material, but if we did chose
to return to it, we would likely produce a monolithic course in Rust
using [BDK](https://github.com/rust-bitcoin/rust-bitcoin).

---

_All of these deprecated sections are offered "as is". They are
out-of-date and may refer to libraries that are no longer available,
that have changed, or that are no longer usable. Internal links are
likely broken, especially to the main course._