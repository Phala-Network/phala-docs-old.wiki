

# Contents
- [Before Starting](#before-starting)
- [I.Create A Kusama Account and A Stash Account](#icreate-a-kusama-account-and-a-stash-account)
- [II.Start Staking (Nomination)](#iistart-staking--nomination-)
  * [2.1 Using Phala Stakedrop Page](#21-using-phala-stakedrop-page)
  * [2.2 Using Polkadot.js](#22-using-polkadotjs)
  * [2.3 Using MathWallet VPOS](#23-using-mathwallet-vpos)
  * [2.4 Using PolkaWallet](#24-using-polkawallet)
- [III. Reward Claiming](#iii-reward-claiming)


### `Click The Picture for Video Tutorial`

[![](https://imgkr.cn-bj.ufileos.com/23061105-6300-4151-a3af-592a4a07018f.png)](https://lbry.tv/@CryptoHustler101:8/Phala-Stakedrop:0)

presented by [CryptoHustler101](https://lbry.tv/@CryptoHustler101:8)


### `How to Set ETH Address for Reward Claiming`

Open: https://stakedrop.phala.network/#/stakedrop/setethaddress

![](https://imgkr.cn-bj.ufileos.com/da3175bc-a277-4fd1-b92a-44049c551b6b.png)

# Before Starting
- [What is KSM](https://kusama.network/)
- [How to obtain KSM](https://guide.kusama.network/en/latest/start/claims/)
- [What is nominator](https://wiki.polkadot.network/docs/en/maintain-nominator)
- [What is validator](https://wiki.polkadot.network/docs/en/maintain-validator)
- [What is KSM Stakedrop](https://medium.com/phala-network/meet-the-first-of-its-kind-ksm-stakedrop-by-phala-10f0bc73432a)
- [Is it legal or recognized by Kusama official](https://twitter.com/PhalaNetwork/status/1258405063552151553)

# I.Create A Kusama Account and A Stash Account
1. Open [Polkadot.js](https://polkadot.js.org/apps/#/explorer);
2. Go to `Settings` > `Remote Node` > `Address prefix`, Click `Save and Reload`;
3. Go to `Account` > `Add Account`;
4. Follow the instruction.

![](https://imgkr.cn-bj.ufileos.com/ef45f814-83ca-4499-b311-9d935229a5b5.png)

![](https://imgkr.cn-bj.ufileos.com/be654558-701d-4081-98fe-45076ac8cec1.png)

![](https://imgkr.cn-bj.ufileos.com/b8584f25-59b1-4f93-b87d-df494c1f1e28.png)

![](https://imgkr.cn-bj.ufileos.com/9d92e144-4c7f-464c-b7f2-f9b73fc75540.png)

5. Open [Polkadot.js](https://polkadot.js.org/apps/#/explorer);
6. `Staking` > `Account actions` > `New stake`
7. `stash account` = where you deposit your KSM; `controller account` = which will be used to nominate validators and receive returns. 
8. Input the amount of KSM you want to stake **(should be less than the total amount)**;
9. Click `Bond`; 
10. Input your password and click `Sign and Submit`;

![](https://imgkr.cn-bj.ufileos.com/6baf59b2-47ac-4634-9f0c-4c533208f5a6.png)

![](https://imgkr.cn-bj.ufileos.com/63f1e6a0-c916-46f6-915f-65dd3176270d.png)

![](https://imgkr.cn-bj.ufileos.com/ccd765ab-92e7-4f23-be0e-739012cf281d.png)

# II.Start Staking (Nomination)
There are 4 options for you to proceed stakedrop. </br>
If you've been familiar with Kusama nomination, all you need to do is nominate as usual but change your validators to the whitelisted ones. 

## 2.1 Using Phala Stakedrop Page
1. Open [Phala stakedrop page](https://stakedrop.phala.network/#/stakedrop/stake)
2. Click `Stakedrop`, you'll see 4 buttons in the middle. 

![](https://imgkr.cn-bj.ufileos.com/d8b15147-04a1-4cb1-81c7-72538c473f21.gif)

3. Click `Calculator`, input the amount and time you want to stake, you'll see the minimum PHA return and ideal PHA return down below. 

![](https://imgkr.cn-bj.ufileos.com/34956900-df44-469b-8c9d-713095f32363.gif)

4. Click `Join`, or `Participate`, you'll see all the whitelist validators

![](https://imgkr.cn-bj.ufileos.com/1ebd4893-5db2-4751-a502-1dc8216c9555.gif)

5. Input the amount of KSM you want to stake, and click `Select Best`, it will automatically select a group of 16 validators who guarantee the scientific return rate. 

![](https://imgkr.cn-bj.ufileos.com/33aa5d76-c77d-4ffb-aad4-fff78e832ff1.gif)

6. Click `Nominate`, and confirm your nomination. 

![](https://imgkr.cn-bj.ufileos.com/93dbbb24-cb0a-4b05-be71-e6ee538bd218.gif)

7. Go back to `Staking ` > `Account actions`, you'll see your validators and a button to `stop` to your nomination. 

![](https://imgkr.cn-bj.ufileos.com/d6c653c7-e546-48ad-bf54-20073ff5892f.gif)

You may also use this page to track the return rate and staking information every day as well. 


## 2.2 Using Polkadot.js

1. Click `Nominate`;
2. Turn off `Use an automatic selection of the currently most profitable validators`
3. Open and check [the whitelisted validators](https://docs.google.com/spreadsheets/d/1rHByHRy-YYYrBzFUY27N99wNI4r-YH97gVoS8i2wJMA/edit?usp=sharing), copy their addresses, search them in the list, click to choose. **You can stake for at most 16 validators.**
4. If you are sure about your validators, click `Nominate`. 

![](https://imgkr.cn-bj.ufileos.com/b2ca6126-8801-41a0-a58a-c9fb061556a8.png)

![](https://imgkr.cn-bj.ufileos.com/6ffa1c15-3ac0-4fb7-adb2-781c8bafdf56.png)

![](https://imgkr.cn-bj.ufileos.com/e60d4262-3c99-405b-91ec-239d3aba1cdc.png)

![](https://imgkr.cn-bj.ufileos.com/12109bb6-eda7-4a94-ae45-f508b35a4989.png)


## 2.3 Using MathWallet VPOS
Follow the [instructions by MathWallet](http://blog.mathwallet.org/?p=1344).


## 2.4 Using PolkaWallet
1. Lead your KSM account into PolkaWallet
2. Create `stash account`
3. Click `Nominate`
4. Copy the address of whitelist validators into PolkaWallet
5. Sign and Complete.

## 2.5 Using HashQuart
1. Open https://labs.hashquark.io/#/polka/account
2. Click `Wallet`
3. Click `Nominate`
4. Follow the instruction. Please do be aware that no matter what tool you use, you can only receive PHA rewards after staking to whitelist validators. 

![](https://imgkr.cn-bj.ufileos.com/78bc7b82-2910-4479-88fd-c169da20095b.png)


# III. Reward Claiming

PHA will be automatically calculated according to the time and amount you stake. [See how it's calculated → ](https://medium.com/phala-network/phala-airdrop-program-wave-i-94bc418d384a)

Stakedrop PHA will be dropped into your ETH address as an ERC20 token after the event is ended (15th Aug). We will collect your ETH address and publish the reward-claiming list before sending PHA. ERC20 PHA can be exchanged into Phala native PHA in 1:1 after Phala mainnet launches soon (June or July). 

You can join our community for the prize-giving news or Phala updates. 

 [![](https://img.shields.io/badge/Join-Telegram-blue)](https://t.me/phalanetwork) [![](https://img.shields.io/badge/Join-Discord-green)](https://discord.gg/zzhfUjU) [![](https://img.shields.io/twitter/follow/PhalaNetwork?label=Follow&style=social)](https://twitter.com/PhalaNetwork) 