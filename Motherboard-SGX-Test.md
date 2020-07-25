

## Why We Started This Bounty
 
Since 2018, Phala has evolved from a technical theory to[  **a crucial member in Polkadot ecosystem** ](https://twitter.com/PhalaNetwork/status/1235551833206095872), as the creator of the first crosschain confidential smart contract platform,[  **a nominee of the Web3 Foundation Grant**,](https://twitter.com/web3foundation/status/1166015794230321153) and[  **a project elected in Parity’s Builders Program** ](https://www-parity-io.cdn.ampproject.org/c/s/www.parity.io/announcing-the-initial-participants-in-the-substrate-builders-program/amp/). We’ve been building our community and receiving attention from some of the top media.

Phala is designed to be the infrastructure of confidentiality in Web3.0. We are proud of our highlights: interoperability, commercialization adaptability, developer-friendly design, fair token distribution, liquid democracy governance … but Phala alone cannot fulfill the value of web3.0. Every day,  **thousands of people are still suffering from data leak and privacy invading, willingly or unwillingly.**  Before changing anything, we need to realize the need for change.

Hereby we launched  **“The Awakening of Privacy” Program: a series of bounties and campaigns**  to present what Phala Network can do and how we will do it. It’s an invitation to all of you who care about privacy, data, and information, a red pill against data monopolies who have been abusing our privacy for so long, and a remote control with which you can change the way how everyone’s data is owned and valued.

It’s happening: taking back your control on DATA and PRIVACY, easier than ever. Become a Phala miner, run your computer 24/7, no PoW calculations, no hardware spendings, and you are already contributing to the privacy revolution around the world.

Now let’s start with this: the motherboard SGX mining test.

## What You Need

Phala Network consists of two layers: the consensus layer and the computing layer. The former will be maintained by NPoS nodes, while the latter to be supported by TEE miners who provide continuous and steady computing power through our Matrix mining.

It’s simple to be a Phala miner:

* A device with Intel CPU;
* Keep your node online.

Normally, at this stage, a project should announce a list of qualified hardware for people to join mining; but in Phala Network, qualified hardware could be  **INNUMERABLE**  because all we know is we need Intel CPUs :(

And here comes the idea: it would more efficient with more people attending instead of purchasing all the potential devices by ourselves :)

**If you happened to have one or more Intel devices (both desktop or laptop work), PLEASE JOIN OUR TEST, and WIN YOUR REWARDS! 👇👇👇**

## Prize Giving

* **100 PHA**  for each passed device

## Procedure:

1. [MAKE SURE the model of your processor is in the list](https://drive.google.com/file/d/15XRgRMyfslwbcvDfRkjWhyg9Y4Hcxe0Z/view?usp=sharing) 
2. [MAKE SURE no one has tested your device before](https://docs.google.com/spreadsheets/d/1CbSd0R_gwd3uONKUugfUg9uNOTqbb-M9ZnkgYfkaGVQ/edit?usp=sharing);
2. Read the Tutorial down below;
3. Start testing;
4. Claim your reward if your device passed!

## It would be better if you:

* Have at least 1 Intel device, 2 or more would be better (your disk will be erased while installing Ubuntu);
* Know basic operations of Windows system, the experience of Linux would be better (our test would be run on Linux).


### `Note that only devices that passed the test and were not tested before would receive rewards`. 

---

# The Tutorial

## Tech Support

 [![](https://img.shields.io/discord/697726436211163147?label=Phala%20Discord)](https://discord.gg/zzhfUjU) [![](https://img.shields.io/badge/Join-Telegram-blue)](https://t.me/phalanetwork)

Please join our community and `@skysummerice`, Hardware Engineer of Phala Network. 

### `Warning`

Please be aware that this test will **ERASE YOUR DATA** from your original computer. We **STRONGLY** recommend you to process this test on your spare device. After testing, your Windows system will be replaced by **the Linux system**. If you want Windows back, please prepare a Windows installation USB to restore your device afterward.


## Tipps:

- How to identify your CPU: https://www.intel.com/content/www/us/en/support/articles/000006059/processors.html)
- How to identify your motherboard model: https://www.nextofwindows.com/4-ways-to-find-out-whats-the-motherboard-model-inside-your-windows-7-machine

## A Brief of Steps 

1. Make an Installer for Ubuntu;
2. BIOS setting
3. Install Ubuntu;
4. Download our testing files and unzip it;
5. Run the testing

If you are familiar with system operation and linux, it would take less than 30 minutes.

## Before Starting:

1. Make sure you have a Windows computer or laptop, and a USB larger than 8 GB.
2. Backup all your essential files on your original computer, and make an Installer for Windows if you want your Windows system back.
3. Download Ubuntu: https://ubuntu.com/download/desktop/thank-you?version=18.04.4&architecture=amd64
4. Download Rufus: https://github.com/pbatard/rufus/releases/download/v3.9/rufus-3.9.exe
5. Google the key to enter your BIOS setting and start disk selection (keys could be different according to various vendors). Reference: https://www.makeuseof.com/tag/enter-bios-computer/

## #1 Make an Installer for Ubuntu

1. Plug your USB into a USB port on your computer;
2. Open Rufus.exe you just download;
3. Follow the instructions:

Drive Properties ---------------------------------------------

Device: the name of your USB Flash Disk

Boot Selection: click “SELECT”, find where your Ubuntu was downloaded

Partition Scheme: MBR

Target system: BIOS or UEFI

Format Options ---------------------------------------------

Volume label: Leave it

File system: FAT32

Cluster size: 8192 bytes

4. Click `START`. Wait until it’s done.
5. DO NOT REMOVE YOUR USB UNTIL THE TEST IS FINISHED.

## #2 BIOS Setting

1. Restart your computer, quickly press the key to enter BIOS you’ve checked, until it enters a black or blue page;
2. Move your cursor with `↑` `↓` `←` `→` and confirm with Enter;
3. Find `Security` → `Secure Boot` → `Disabled` (turn it off);
4. Find `Boot` → `Boot Mode` → `UEFI` → `Abled` (turn it on);
5. Find `Boot Priority` → `Linpus Lite` (or any other name that is different from Windows);
6. Press `F10` to save;
7. Wait for it to start up as normal. Then restart your computer. It should be able to enter the Ubuntu system.

## #3 Install Ubuntu (which will erase your disk)

To install with partition, you might need to follow this instruction: https://itsfoss.com/install-ubuntu-dual-boot-mode-windows/

Phala will not be responsible for any later crashes or data loss if you choose this plan.

1. Wait until it jumps out a black page.
2. Choose `Install Ubuntu`.
3. Choose your language.
4. Follow the trivial instructions.
5. Choose `erase disk and install Ubuntu` when it comes to Installation Types.
6. Follow the trivial instructions until it’s fully settled.

## #4 Download Testing Files

1. Open Firefox, input: http://files.phala.network/phala-test.zip

2. Unzip the file pack to your desktop.

## #5 Run Test

1. Open the folder
2. Right-click and choose `Open in Terminal` in the margin space.

![](https://imgkr.cn-bj.ufileos.com/8ff32c72-7520-492e-9ade-24f443a92df3.png)

3. Input `sudo ./phala-sgx-init.sh`
4. Input `your password` (note that the cursor won’t move while inputting)
5. Wait until it output like:

![](https://imgkr.cn-bj.ufileos.com/00f1570b-f700-4f46-9e29-f900283ccf7e.png)

6. Input: `reboot`, press `enter` and wait until it's rebooted.
7. Open the folder, and right-click, and choose `Open in Terminal` again.
8. Input `sudo ./phala-test.sh`
9. Input `your password`.
10. Wait for it to output the result.

## #6 Checking Results

If it show like:

![](https://imgkr.cn-bj.ufileos.com/3ed3243e-0e07-4341-92f3-06ec5fa35b9b.png)

**CONGRATS! YOU PASSED!**

If it turned out to be the codes below, there might be something wrong and please contact us for technical support:

* `SGX HW TEST FAILED!` your computer didn’t pass the test and will not pass the test because it does not support SGX.
* `SGX Driver is NOT Readly` Might be caused by driver’s issue or BIOS old version. You may have to contact your vendor help center for more help.
* `Phala.Network TestAPP is Crash!` Check your BIOS setting or contact our team members.
* `Test FAILED` Try to input `sudo ./phala-test.sh` and see if it works. Normally it would need 3-4 times. If it didn’t please contact our team members for assistance.

## #7 Claim Your Rewards

Please send your screenshot and ETH address to

- `@ylylenlen` in [Phala Telegram](https://t.me/phalanetwork)
- `Antony | Phala#2727` in [Phala Discord](https://discord.gg/FUtZzYH)

Once we identified your device a new type that passed the test, you will receive `100 PHA`. ;)