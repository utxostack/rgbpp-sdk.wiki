### Why 6 BTC block confirmations are required when RBG++ assets leap from BTC to CKB

The 6 confirmations act as a security buffer, making it highly improbable for a malicious actor to reverse the BTC transaction and attempt a double-spend on the CKB side. This mechanism eliminates needing a trusted third party to verify the BTC transaction, promoting a decentralized and secure asset transfer process.

### TxBuilderError: Cannot reference a UTXO that does not belong to "from": hash: xx, index: xx

The error will occur when the UTXO does not belong to your BTC account, please check whether your BTC private key is correct and the BTC address format is [P2WPKH](https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki#p2wpkh)
