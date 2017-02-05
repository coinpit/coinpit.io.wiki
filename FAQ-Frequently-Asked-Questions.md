## Q: I mistakenly sent my btc deposit to the A/C equity address of my account, can this be moved into my margin account?

We cannot move it, but you can. 

You can sweep the private key into a wallet such as mycelium or breadwallet or copay.

Simply go to Account->Manage Key->Current Key and scan the private key QR code with your wallet.

The sweep feature will move coins into your wallet.

If you prefer to use electrum or other wallet that does not support QR scanning, copy the private key (at the bottom of the Current Key tab) into electrum Wallet->Private Keys->Sweep

Once swept, our suggestion is to clear and create a new account and deposit into your new multisig account 

## Q: I get a "failed to contact server" 

If you just closed and opened your laptop, occasionally connection takes a bit longer than normal. It should fix itself in a couple of seconds. Ocassionally, VPN can cause these DNS resolution issues. Try connecting without a VPN or a different VPN

## Q: I do not see my balances

Your balances come straight from the blockchain (not from coinpit servers). You can always check on the blockchain to see if your balances are correct. VPN can cause issues that temporarily disrupt DNS. Try with no/other VPN.

## Q: How long does it take for unsettled P&L to become confirmed so I can withdraw my profit?

Unsettled P&L is settled everyday at 3:15 UTC. The settlement transaction confirms usually within 30 mins and is ready for withdrawal.

Occasionally some of the P&L is not settled due to dust outputs or other reasons. This amount is usually settled on the next day

## Q: Trouble clearing margin

Is there an error message? Can you tell us your margin account address?

Possible causes are:

1. You have open positions and orders that prevent transferring the amount you want. By default the UI fills in the max amount that can be transferred.
1. Your balance on margin account is unconfirmed. ("Unconfirmed" is highlighted and non-zero). Once its confirmed you can try again. 
1. The amount has been transferred but waiting confirmation on bitcoin network.

