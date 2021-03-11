# Frequently Asked Questions

**1. The no fees for token transfers - is that something that will change in the future or will it always be the case?**

They'll always be free and a fee is always going to be optional in order to prioritize a transaction. In case of a saturated network these may come in handy. But we don't predict that being the case at this point.

**2. Is there any way to pre-sign a transaction and send it to a node via an api so we don't need to host our own node since we will be relying on a third party block explorer for most data anyway?**

Yes. All transactions can be created offline and then sent to the network. See the details regarding ​how to create a transaction​.

**3. How do I monitor transfers in (deposits)?**

It’s possible via block-explorer API where you can find all data processed by the network and selected via majority as trusted and correct.

**4. How do I confirm if transfers out succeeded (withdrawals)?**

There are two confirmations:
- Until the transaction is in a snapshot, it will be present on all nodes. Once you send the transaction to the network via POST endpoint, it will return the transaction hash as a response. It can be checked via load-balancer if the network has accepted the transaction correctly.

Note: transaction in this state is unconfirmed!

- When the checkpoint block containing the transaction will be put to the snapshot, the block explorer will process it and the transaction can be checked via block-explorer API, if the network processed and confirmed the transaction.

Note: transaction in this state is confirmed!

**5. I see fees need to be passed to send a transaction. How are fees calculated? I see no way to calculate current network congestion and get a fee estimate.**

Don't worry about fee's for now. These are mostly intended for big data feeds. For token transactions, they are not needed.