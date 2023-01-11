A **Ledger Nano S** is a hardware wallet, which is a very secure storage for private keys. **Ledger Nano S** also allows it's owner to sign blockchain transactions.

## Before you begin

 - Your **Ledger Nano S** device is [initialized](https://support.ledgerwallet.com/hc/en-us/articles/360000613793) and has the [latest firmware](https://support.ledgerwallet.com/hc/en-us/articles/360002731113-Update-Ledger-Nano-S-firmware)
 - [Ledger Live](https://www.ledger.com/ledger-live) is installed and ready to use
 - Your Nano S device is connected to the computer.

## Install the MultiversX app on your Nano S device

1. In Ledger Liver, open the Manager
2. On the device, confirm (allow) interaction with the Manager
3. In Ledger Live, find MultiversX in the app catalog and choose _Install_
4. On the device, you see the message _Processing..._
5. Soon, the app installation is confirmed.

## Use your Nano S device with the CLI TestApp

1. Download the companion **TestApp** from [this page](https://github.com/multiversx/mx-ledger-nano/releases/latest)
2. If you are using Linux or MacOS, mark the _TestApp_ as executable by running `chmod +x ./ElrondTestApp*` in a terminal
3. Connect your device to the computer and unlock it
4. Open the MultiversX app on the device
5. Open the CLI TestApp in a terminal
6. You are prompted to confirm your MultiversX address on the device
7. After confirmation, your ERD balance is displayed in the TestApp.

## Sign MultiversX transactions through your Nano S device

1. After confirming your address on the device, you are asked to initiate a transaction
2. First, enter the destination address, that is, the MultiversX address of the recipient
3. Afterwards, enter the amount of EGLD to send
4. You are prompted to confirm the details of the transaction on the device
5. After checking the displayed details, select **Sign transaction** on the device
6. The CLI TestApp receives the signature and issues the transaction to the blockchain
7. A transaction identifier is displayed in the TestApp.

## Further Developments

In the near future, the **CLI TestApp** will be replaced by a companion app with more features. Furthermore, signing transactions through your Ledger device will be supported directly from the [MultiversX Web Wallet](https://wallet.multiversx.com).