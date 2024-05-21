## Block producer
```
cardano-cli query protocol-parameters \
    --mainnet \
    --out-file $NODE_HOME/params.json
```

## Airgapped
### Back up the pool.cert file and create a new one
```
cardano-cli stake-pool registration-certificate \
    --cold-verification-key-file $HOME/cold-keys/node.vkey \
    --vrf-verification-key-file vrf.vkey \
    --pool-pledge 1000000000 \
    --pool-cost 170000000 \
    --pool-margin 0.20 \
    --pool-reward-account-verification-key-file stake.vkey \
    --pool-owner-stake-verification-key-file stake.vkey \
    --mainnet \
    --single-host-pool-relay <dns based relay, example ~ relaynode1.myadapoolnamerocks.com> \
    --pool-relay-port 6000 \
    --metadata-url <url where you uploaded poolMetaData.json> \
    --metadata-hash $(cat poolMetaDataHash.txt) \
    --out-file pool.cert
```

If you're changing pledge backup the deleg.cert file and make a new one.

```
cardano-cli stake-address delegation-certificate \
    --stake-verification-key-file stake.vkey \
    --cold-verification-key-file $HOME/cold-keys/node.vkey \
    --out-file deleg.cert
```

Copy both the pool.cert and deleg.cert to the block producer.

## Back on the Block Producer

Get the current slot

```
currentSlot=$(cardano-cli query tip --mainnet | jq -r '.slot')
echo Current Slot: $currentSlot
```

Find a utxo you want to use for the transaction. 
```
cardano-cli query utxo \
    --address $(cat payment.addr) \
    --mainnet
```
From that output, grab a utxo (without an nft attached) and its TxIx and balance.

Start building the transaction
```
cardano-cli transaction build-raw \
    --tx-in <UTXO>#<TxIx> \
    --tx-out $(cat payment.addr)+<that utxo's balance in lovelace> \
    --invalid-hereafter $((${currentSlot}+10000)) \
    --fee 0 \
    --certificate-file pool.cert \
    --certificate-file deleg.cert \
    --out-file tx.tmp
```

Calculate the fee for the transaction.
```
fee=$(cardano-cli transaction calculate-min-fee \
    --tx-body-file tx.tmp \
    --tx-in-count 1 \
    --tx-out-count 1 \
    --mainnet \
    --witness-count 3 \
    --byron-witness-count 0 \
    --protocol-params-file params.json | awk '{ print $1 }')
echo fee: $fee
```

Get the balance that should be returned to the utxo.
```
txOut=$((${total_balance}-${fee}))
echo txOut: ${txOut}
```

Finalize that by changing the fee and the tx-out
```
cardano-cli transaction build-raw \
    --tx-in <UTXO>#<TxIx> \
    --tx-out $(cat payment.addr)+${txOut} \
    --invalid-hereafter $((${currentSlot}+10000)) \
    --fee ${fee} \
    --certificate-file pool.cert \
    --certificate-file deleg.cert \
    --out-file tx.raw
```

Copy tx.raw to the airgapped machine.

## Airgapped
Sign the transaction with the 3 witnesses.
```
cardano-cli transaction sign \
    --tx-body-file tx.raw \
    --signing-key-file payment.skey \
    --signing-key-file $HOME/cold-keys/node.skey \
    --signing-key-file stake.skey \
    --mainnet \
    --out-file tx.signed
```

Copy that tx.signed to the Block Producer

## Block Producer
Sumbit that transaction
```
cardano-cli transaction submit \
    --tx-file tx.signed \
    --mainnet
```

Verify it's all happy at the change of the next epoch.
```
cardano-cli query ledger-state --mainnet > ledger-state.json
jq -r '.esLState._delegationState._pstate._pParams."'"$(cat stakepoolid.txt)"'"  // empty' ledger-state.json
```