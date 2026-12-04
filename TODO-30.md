# TODO List for v3.0 of Learning Bitcoin

The following is a listing of work done to produce LBTCftCL v3.0.

## Finalization Day #3 (12/3)

1. Decide on Appendices
2. Move Lightning & Software Sections
3. Archive Hardware Wallets
4. Create ToC for Archived Content</strike
5. Merge Content
6. Move Web Publication to New Branch
7. Look Through Issues/PRs
8. Update README.md
9. Decide on Redoing PSBT Diagrams with Constructor role per https://github.com/bitcoin/bips/blob/master/bip-0370.mediawiki
10. Add New Linode network options to setup
11. Tag & Release
12. Archive Future TODO Possibilities
13. Consider Other Possibilities for v3.5

## Finalization Day #2 (11/12)

1. Edited Chaptesr 12-21

## Finalization Day #1 (10/29)

1. Edited Chapter 9-11
2. Updated/Revised Chapter 20 (Tor)
3. Updated/Revised Chapter 21 (I2P)
4. Made BTC 32.1 Updates (derivehdkey, addhdkey)

## Immediate TODO (for 10/15): Taproot Finale

1. Got MuSig2 working & Wrote 18.4
2. Wrote 19.2 (Tapscript) & 19.3 (Tapscript Multisig)
3. Edited Chapters 17-19
4. Edited Chapter 8

## Immediate TODO (for 10/1): Cleanup & Taproot

1. Edited all Taproot Sections to Date
2. More Work Trying to Make Musig sigs work (no luck so far!)
3. Wrote 19.0+19.1

## Immediate TODO (for 9/10): Editing

_Jumped ahead to my editing because I didn't have internet access due to Hurricane Lowell impact._

1. Final edit of chapters 1-7

## Immediate TODO (for 8/27): Intro & Taproot

1. Revised/Update 1.0 & 1.1 Intros
2. Expunged Lightning from Course
3. Wrote 18.2: Creating Taproot Addresses
4. Wrote 18.3: Signing with FROST
5. Worked on 18.4: Signing with MuSig2

## Immediate TODO (for 8/13): Taproot

1. Wrote + Edited 17.0: Taproot Chapter Head
2. Wrote + Edited 17.1: Breaking Down Taproot
3. Wrote + Edited 17.2: Updating to Taproot
4. Wrote 18.0: Schnorr Chapter Head
5. Wrote 18.1: Understanding Schnorr

## Immediate TODO (for 8/6): Cleanup & Taproot

1. Updated Scripts to BTCC 31.1
2. Removed "" Wallet per 31.1
3. Edited 16.4
4. Reformatted Output of Chapter 5-6
5. Planned Out Chapter 17-19 on Taproot

## Immediate TODO (for 7/23): Miniscript

1. Write 16.3: Miniscript & Descriptors
2. Write 16.4: BDK

## Immediate TODO (for 7/9): Scripts

1. Revise Chapter 15
2. Wrote & Edited 16.0-16.1: Intros
3. Wrote 16.2: Converting Miniscript
4. Reformatted Output of Chapters 1-4

## Immediate TODO (for 6/25): Scripts

1. Edit §12.0, 12.1
2. Incorporate P2WSH into Rest of Chapter 12
3. Revise Chapter 13
4. Revise Chapter 14
5. Plot Out New Chapter 16, miniscript

## Immediate TODO (for 6/11): Scripts

1. Investigate Miniscript & BDK
2. Revise Chapter 11
3. Revise §12.0, §12.1

## Immediate TODO (for 5/28): Other CLI Tools

1. Edit 10.3
1. Write 10.4: Exporting Keys from Bitcoin-CLI
2. Write 10.5: Storing Keys with Envelope
3. Rewrite 10.0: Chapter Intro

## Immediate TODO (for 5/14): Other CLI Tools

1. Test Out Means for Moving Master Key into Bitcoin CLI
2. Write 10.0: Intro to Import/Export
3. Write 10.1: Creating Seeds with Seedtool
4. Write 10.2: Transforming Keys with Keytool
5. Write 10.3: Importing Keys into Bitcoin-CLI

## Immediate TODO (for 4/30): Hardware Wallets & Book & Locktime

1. Edit §8.4: Animated QRs
2. Get README & Ch. 8 Summary up to date with new section ordering
3. Prepare Index for Mkdocs
4. Prepare MkDocs for Chapters 1-8
5. Update Chapter 9 on Locktime

## Immediate TODO (for 4/16): Multisigs & PSBTs

1. Make final decisions on what to include in §7.3: Spending Multisigs
2. Rewrite §7.3
3. Reorg/Create New §8.2: "Advanced Functions for PSBTs"
4. Reorg/Create New §8.3: "Other Use Cases for PSBTs"
5. Write §8.4: Creating Animated QRs

## Immediate TODO (for 4/2): Multisigs & PSBTs

1. See if Signet faucets or back and if not consider solutions
2. Edit §7.1 + 7.2 on Multisigs
3. Edit/Revise §4.2 on Creating Descriptors
4. Renumber links on chapters 5+6
5. Rewrite §8.1 to be specifically "Spending Multisigs with PSBTs"

## Immediate TODO (for 3/26): Multisigs & Descriptors

1. Update §6.1 for creating different types of multisigs.
2. New §6.2: creating multisigs from descriptors.
3. Break Chapter Three into Chapters 3 + 4.
4. New §4.2: Integrating Addresses & Descriptors.

## Immediate TODO (for 3/12): Cleanup

1. Bring chapter 1 up to date
2. Clear Recent PRs
3. Bring chapter 2 up to date
4. Replace Gordian Server in §2.2 with Fully Noded Server
5. Double check §3.1 + 3.2
6. Put in some discussions about how we'll later import seed words in §3.4
7. Lightly edit §5.0, §5.1, §5.3 for updates.
8. Updated §5.2 for changes to RBF in recent years.

## Immediate TODO (for 2/26): Sending Transactions

1. Rewrite transaction fees in §4.1 to talk about vB, et al
2. Add sendall RPC to §4.1
3. Add args variable option to §4.3
4. Add Freezing Coins to §4.4
4. Check & Revise §4.1-4.5
6. Remove §4.6 on Segwit
7. Write New §4.6 on Sending to Different Addresses

## Immediate TODO (for 2/19): Segwit

1. Reorg of Chapter 3
2. Edit Updated Content in §3.3+3.4
3. Write new Understanding Addresses (§3.5)
4. Write new QR Code Interlude (§3.6)
5. Update §3.7 to fit into new flow
6. Update §3.7a to fit into new flow

## Immediate TODO (for 2/5): Descriptor Wallets

1. Edit §3.1-3.2, esp. for any references to legacy addresses (Still need to update `bitcoin-cli -getinfo` command) 
2. Update §3.3 to use a descriptor wallet 
3. Update any mentions of classic wallets (done for this section, need to watch in other sections)
4. Thoroughly rewrite §3.4 for new focus on descriptors, possibly expanding to two sections.
6. Remove all references to things appearing at certain versions (they're all pretty standardized now)
7. But write a note early on about potential missing features

## Immediate TODO (for 1/22): Signet

1. Update Stackscripts to support/default signet
2. Update non-Linode script too
3. Revise §2.1 for newest Stackscript
4. Puzzle out organization for overall project (largely based on updates below and remaining Issues)
5. Change testnet to signet + list out network options

## Initial TODO (for 1/15): Setup

1. Update Standup Script for BTC 30.2 & Debian 13
2. Work through PRs & Issues
3. Tag 2.2.1 and Branched 3.0
4. Log relevant updates for Bitcoin Core up to 30.2

