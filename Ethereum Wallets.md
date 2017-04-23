The main Ethereum wallets are:
* Ethereum Wallet / Mist
* Parity
* MyEtherWallet

This page contains the information required to interact with the Blockswap tokens with your wallets listed above.

If you would like to use a hardware wallet, consider the Ledger Nano S which integrates with Ethereum Wallet / Mist and MyEtherWallet. The Ledger Nano S also integrates with Parity, but currently only allows access to the first derived account. For further information see [Using The Ledger Nano S With MyEtherWallet, Go Ethereum and Parity, Without Chrome](https://www.bokconsulting.com.au/blog/using-the-ledger-nano-s-with-myetherwallet-go-ethereum-and-parity-without-chrome/).

See [Accounts, Addresses, Public And Private Keys, And Tokens](https://theethereum.wiki/w/index.php/Accounts,_Addresses,_Public_And_Private_Keys,_And_Tokens) for further information.

This page will use the [INC ‐ Incent](INC-%E2%80%90-Incent) token for the example screens. Replace the contract address, decimal places and Application Binary Interface with the appropriate settings for the token you are intending to use.


<br />

<hr />

**Table of contents**

* [The Wallets](#the-wallets)
  * [Ethereum Wallet / Mist](#ethereum-wallet--mist)
  * [Parity](#parity)
  * [MyEtherWallet](#myetherwallet)
* [Ethereum Gas](#ethereum-gas)
* [Watch Token Contract](#watch-token-contract)
  * [Watch Token Contract In Ethereum Wallet / Mist](#watch-token-contract-in-ethereum-wallet--mist)
  * [Watch Token Contract In Parity](#watch-token-contract-in-parity)
  * [Watch Token Contract In MyEtherWallet](#watch-token-contract-in-myetherwallet)
* [Watch Token](#watch-token)
  * [Watch Token In Ethereum Wallet / Mist](#watch-token-in-ethereum-wallet--mist)
  * [Watch Token In Parity](#watch-token-in-parity)
  * [Watch Token In MyEtherWallet](#watch-token-in-myetherwallet)
* [Check Your Token Balance](#check-your-token-balance)
  * [Check Your Token Balance On EtherScan.io](#check-your-token-balance-on-etherscanio)
  * [Check Your Token Balance In Ethereum Wallet / Mist](#check-your-token-balance-in-ethereum-wallet--mist)
  * [Check Your Token Balance In Parity](#check-your-token-balance-in-parity)
  * [Check Your Token Balance In MyEtherWallet](#check-your-token-balance-in-myetherwallet)
* [Transfer Your Tokens](#transfer-your-tokens)
  * [Transfer Your Tokens In Ethereum Wallet / Mist](#transfer-your-tokens-in-ethereum-wallet--mist)
  * [Transfer Your Tokens In Parity](#transfer-your-tokens-in-parity)
  * [Transfer Your Tokens In MyEtherWallet](#transfer-your-tokens-in-myetherwallet)
* [Move Your Tokens To Waves](#move-your-tokens-to-waves)
  * [Move Your Tokens To Waves In Ethereum Wallet / Mist](#move-your-tokens-to-waves-in-ethereum-wallet--mist)
  * [Move Your Tokens To Waves In Parity](#move-your-tokens-to-waves-in-parity)
  * [Move Your Tokens To Waves In MyEtherWallet](#move-your-tokens-to-waves-in-myetherwallet)

<br />

<hr />

## The Wallets

### Ethereum Wallet / Mist

Installation URL: https://github.com/ethereum/mist/releases

Ethereum Wallet is a Dapp (decentralised application) running within the Mist browser. You can download the Ethereum Wallet or Mist. If you download Ethereum Wallet, you can start it in Mist mode by adding the command line parameter `--mode mist`.

Ethereum Wallet using `geth`, the Go-Ethereum node client to communicate with the Ethereum network. It will automatically download, install and run `geth`. Alternatively, you can download `geth` from https://github.com/ethereum/go-ethereum/releases and manually start `geth`. When you have manually started `geth`, Ethereum Wallet will find this instance and use it to communicate to the Ethereum network.

If you find that your Ethereum Wallet / Mist is synching very slowly, see [Ethereum Wallet Syncing Problems](https://theethereum.wiki/w/index.php/Ethereum_Wallet_Syncing_Problems).

<br />

### Parity

Installation URL: https://parity.io/parity.html

The Parity wallet is an Ethereum node client written in Rust and is faster to sync compared to Ethereum Wallet / Mist. 

Run the Parity application with the `--warp` command line parameter for a quick (not a full archive) sync of the Ethereum blockchain.

When the Parity wallet has synced the blockchain, you can browse the wallet UI by browsing http://localhost:8080 .

Alternatively, you can run Parity with the `--geth` command line parameter and use Ethereum Wallet / Mist as your front-end GUI. 

<br />

### MyEtherWallet

Web URL: https://www.myetherwallet.com

MyEtherWallet is a client-side JavaScript web wallet. There is no syncing required to use this wallet. To access your accounts, you will have to upload your JSON account file and unlock your account by supplying your password.

<br />

<hr />

## Ethereum Gas

Transactions on the Ethereum network require ethers to pay for the gas (transaction fee). Your account will need a non-zero ether balance for tokens to be sent from the account.

You may find some of your transactions failing due to an "Out of gas" error. There could be one of two reasons for this:

* You have not supplied enough gas to pay for the transaction
* Your contract execution is failing due to some other reason, e.g., insufficient tokens to send.

If you are certain it is not due to the second reason above, try increasing the amount of gas sent with the transaction. You will find this setting on the advanced configuration or final confirmation stage of sending the transaction:

* In Ethereum Wallet / Mist, there is a blue underlined gas amount in the final transaction sending page. You can click on this field and change the gas supplied if required.
* In Parity, select **advanced sending options** to view the parameters to change the amount of gas you supply with the transaction.
* In MyEtherWallet, modify the gas amount in the **Gas Limit** field in the Send Transaction page.

<br />

<hr />

## Watch Token Contract

Watch your token contract in your wallet by entering your token contract address and the token Application Binary Interface. This information is provided for each of the tokens listed in the menu to the right.

<br />

### Watch Token Contract In Ethereum Wallet / Mist

* Select the **CONTRACTS** tab on the top right
* Scroll down and click on **WATCH CONTRACT**
* Enter the token *contract name* in the **CONTRACT NAME** field
* Enter the token *contract address* in the **CONTRACT ADDRESS** field
* Enter the token's *Application Binary Interface* in the box under the **JSON INTERFACE** label
* Click **OK**

Here is a screenshot of watching the [INC ‐ Incent](INC-%E2%80%90-Incent) token contract:
![](https://github.com/bokkypoobah/Blockswap/blob/master/images/EthereumWalletINCWatchContract.png)

Click on the contract you have just watched. You can enter an address in the **Balance of** field to check your account's token balance. Note that the balance is displayed as a [natural number](Home#blockswap-dual-waves--ethereum-tokens), so you will have to divide this number by 10^{token decimal places}. You can also see the functions that you can execute:

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/EthereumWalletINCWatchContractBalanceOfAndFunctions.png)

<br />

### Watch Token Contract In Parity

* Navigate to http://localhost:8080
* Select the **CONTRACTS** tab in the top menu
* Click on the **+ WATCH** menu
* Select **Custom Contract**
* Click on **-> Next**
* Enter the *contract address* under the **network address** field
* Enter the token *contract symbol* under the **contract name** field
* Enter the token *contract name* under the **(optional) contract description** field
* Enter the token's *Application Binary Interface* in the box under the **contract abi** label
* Click **+ ADD CONTRACT**

Here is a screenshot of watching the [INC ‐ Incent](INC-%E2%80%90-Incent) token contract:
![](https://github.com/bokkypoobah/Blockswap/blob/master/images/ParityINCWatchContract.png)

<br />

### Watch Token Contract In MyEtherWallet

* Navigate to https://myetherwallet.com/#contracts
* Select the **Contracts** tab on the top menu
* Enter the token *contract address* in the **Contract Address** field
* Enter the token's *Application Binary Interface* in the box under the **ABI / JSON Interface** label
* Click **Access**

Here is a screenshot of watching the [INC ‐ Incent](INC-%E2%80%90-Incent) token contract:
![](https://github.com/bokkypoobah/Blockswap/blob/master/images/MyEtherWalletINCWatchContract.png)

When you click on **Access**, you can then **Select a function** as shown below:
![](https://github.com/bokkypoobah/Blockswap/blob/master/images/MyEtherWalletINCWatchContractFunctions.png)
 
<br />

<hr />

## Watch Token

Watch your token in your wallet by entering your token address in your wallet. This information is provided for each of the tokens listed in the menu to the right.

<br />

### Watch Token In Ethereum Wallet / Mist

* Select the **CONTRACTS** tab on the top right
* Scroll down to the bottom of the screen and click on **WATCH TOKEN**
* Enter the token *contract address* in the **TOKEN CONTRACT ADDRESS** field
* Click **OK**
 
![](https://github.com/bokkypoobah/Blockswap/blob/master/images/EthereumWalletINCWatchToken.png)

<br />

### Watch Token In Parity

You should not have to enter the Watch Token information in Parity as I have already registered the token in the Parity token registry. But if you want to watch an unregistered token, then:

* Navigate to http://localhost:8080
* Select the **CONTRACTS** tab in the top menu
* Click on the **+ WATCH** menu
* Select **Token**
* Click on **-> Next**
* Enter the *contract address* under the **network address** field
* Enter the token *contract symbol* under the **contract name** field
* Enter the token *contract name* under the **(optional) contract description** field
* Enter the token's *Application Binary Interface* in the box under the **contract abi** label
* Click **+ ADD CONTRACT**

Here is a screenshot of watching the [INC ‐ Incent](INC-%E2%80%90-Incent) token contract:
![](https://github.com/bokkypoobah/Blockswap/blob/master/images/ParityINCWatchToken.png)

<br />

### Watch Token In MyEtherWallet

* Navigate to https://myetherwallet.com/#view-wallet-info
* Select the **View Wallet Info** tab on the top menu
* Enter the token *contract address* under the **Address** field
* Enter the token *symbol* under the **Token Symbol** field
* Enter the token *decimal places* under the **Decimals** field
* Click **Save**

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/MyEtherWalletINCWatchToken.png)

Your token balance is now automatically displayed for your account:
![](https://github.com/bokkypoobah/Blockswap/blob/master/images/MyEtherWalletINCWatchTokenAccountBalance.png)

<br />

<hr />

## Check Your Token Balance

### Check Your Token Balance On EtherScan.io

You can view your token balance by entering your token contract address in https://etherscan.io/token-search then clicking on the Search button:

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/EtherScanERC20Search.png)

Then click on the token address listed:

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/EtherScanERC20Found.png)

You can then see the token information:

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/EtherScanERC20View.png)

You can then enter your account address in the Filter By field and clicking on the Apply button:

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/EtherScanERC20AccountBalance.png)


<br />

### Check Your Token Balance In Ethereum Wallet / Mist

Once you [Watch Token Contract In Ethereum Wallet / Mist](#watch-token-contract-in-ethereum-wallet--mist), your token balance will be shown next to your account in the **WALLETS** tab as follows:

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/EthereumWalletAccountTokenBalance.png)

<br />

### Check Your Token Balance In Parity

If I have not already registered your token in the Parity registry, [Watch Token In Parity](#watch-token-in-parity). Your token balance will be shown next to your account in the **ACCOUNTS** tab:

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/ParityINCAccountTokenBalance.png)

<br />

### Check Your Token Balance In MyEtherWallet

Once you [Watch Token In MyEtherWallet](#watch-token-in-myetherwallet), your token balance is now automatically displayed for your account:

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/MyEtherWalletINCWatchTokenAccountBalance.png)

<br />

<hr />

## Transfer Your Tokens

[Watch Token Contract](#watch-token-contract), then select the token contract. Select the "Transfer" function. Enter the address you want to transfer your tokens to, and the amount of tokens you want to transfer. Then authorise your transaction.

### Transfer Your Tokens In Ethereum Wallet / Mist

[Watch Token Contract In Ethereum Wallet / Mist](#watch-token-contract-in-ethereum-wallet--mist), then:

* Select the **CONTRACTS** tab on the top right
* Select the token contract you have watched.
* Select the *Transfer* function under the **Select function** field
* Enter the *destination address* under the **to** field
* Enter the *amount* under the **amount** field. Note that the amount is entered as a [natural number](Home#blockswap-dual-waves--ethereum-tokens), so this is the number of tokens multiplied by 10^{token decimal places}
* Select the *source account* under the **Execute from** field
* Click **EXECUTE** and confirm your transaction with your password. If this does not work, try increasing the gas amount

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/EthereumWalletINCTransfer.png)

<br />

### Transfer Your Tokens In Parity

If I have not already registered your token in the Parity registry, [Watch Token In Parity](#watch-token-in-parity). In the **ACCOUNTS** tab, Select the account you want to transfer your tokens from:

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/ParityINCAccountTokenBalance.png)

Click on **-> TRANSFER**, then:

* Select your token under the **type of token transfer** field
* Enter the *destination address* under the **recipient address** field
* Enter the *amount* under the **amount to transfer** field. Note that this amount is entered as the number of tokens - you do **NOT** have to multiply this number by 10^{token decimal places}
* Click **SEND**, then enter your password and click **CONFIRM REQUEST**

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/ParityINCTransfer.png)

<br />

### Transfer Your Tokens In MyEtherWallet

[Watch Token In MyEtherWallet](#watch-token-in-myetherwallet), then:

* Navigate to https://myetherwallet.com/#send-transaction
* Select the **Send Ethers &amp; Tokens** tab on the top menu
* Enter the *destination address* under the **To Address** field
* Select the *token symbol* from the drop down list to the right of the **Amount to Send** field
* Enter the *amount* under the **Amount to Send** field. Note that this amount is entered as the number of tokens - you do **NOT** have to multiply this number by 10^{token decimal places}
* Click **Generate Transaction**, then click on **Send Transaction**

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/MyEtherWalletINCTransferTokens.png)

<br />

<hr />

## Move Your Tokens To Waves

[Watch Token Contract](#watch-token-contract), then select the token contract. Select the "Move To Waves" function. Enter the amount of tokens you want to move and authorise your transaction.

### Move Your Tokens To Waves In Ethereum Wallet / Mist

[Watch Token Contract In Ethereum Wallet / Mist](#watch-token-contract-in-ethereum-wallet--mist), then:

* Select the **CONTRACTS** tab on the top right
* Select the token contract you have watched.
* Select the *Move To Waves* function under the **Select function** field
* Enter the *destination waves address* under the **Waves address** field
* Enter the *amount* under the **amount** field. Note that the amount is entered as a [natural number](Home#blockswap-dual-waves--ethereum-tokens), so this is the number of tokens multiplied by 10^{token decimal places}
* Select the *source account* under the **Execute from** field
* Click **EXECUTE** and confirm your transaction with your password. If this does not work, try increasing the gas amount

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/EthereumWalletINCMoveToWaves.png)

<br />

### Move Your Tokens To Waves In Parity

[Watch Token Contract In Parity](#watch-token-contract-in-parity), then:

* In the **CONTRACTS** menu, select your token contract
* Click **EXECUTE**
* Select the **moveToWaves** under the **function to execute** field
* Enter the *destination waves address* under the **wavesAddress** field
* Enter the *amount* under the **amount** field. Note that the amount is entered as a [natural number](Home#blockswap-dual-waves--ethereum-tokens), so this is the number of tokens multiplied by 10^{token decimal places}
* Click on **POST TRANSACTION**, then enter your password and click **CONFIRM REQUEST**

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/ParityINCMoveToWaves.png)

<br />

### Move Your Tokens To Waves In MyEtherWallet

[Watch Token Contract In MyEtherWallet](#watch-token-contract-in-myetherwallet), then:

* Select the **moveToWaves** function
* Enter the *destination waves address* under the **wavesAddress** field
* Enter the *amount* under the **amount** field. Note that the amount is entered as a [natural number](Home#blockswap-dual-waves--ethereum-tokens), so this is the number of tokens multiplied by 10^{token decimal places}
* Access your wallet by (normally) selecting **Keystore File (UTC / JSON)**, uploading your JSON file and entering your password
* Click on **Write** and confirm your transaction

![](https://github.com/bokkypoobah/Blockswap/blob/master/images/MyEtherWalletINCMoveToWaves.png)