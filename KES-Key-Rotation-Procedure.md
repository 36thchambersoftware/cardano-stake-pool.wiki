## 1. Grab current info from BP

On BP

    cardano-cli conway query kes-period-info --mainnet --op-cert-file $NODE_HOME/node.cert

Make note of these:

    "qKesNodeStateOperationalCertificateNumber": 3,
    "qKesOnDiskOperationalCertificateNumber": 4,

## 2. Make New KES Keys

Get the KES period:

    cardano-cli conway query tip --mainnet

Take the slot number and divide it by the `slotsPerKESPeriod` in the shelley genesis file.

    expr <Current Slot> / <slotsPerKESPeriod>

This might be something like 733. Use this in the creation of the node.cert later.

**Backup the KES keys**        

Now create new KES keys:

    cardano-cli node key-gen-KES --verification-key-file kes.vkey --signing-key-file kes.skey

Move the new kes.vkey to the Air Gapped machine

## 3. Use new KES key to create new node.cert on the Air Gapped Machine

Issue the new node.cert.

    cardano-cli node issue-op-cert \
        --kes-verification-key-file kes.vkey \
        --cold-signing-key-file $HOME/node.skey \
        --operational-certificate-issue-counter $HOME/node.counter \
        --kes-period <startKesPeriod> \
        --out-file node.cert

Copy the new node.cert to the BP and restart cardano.

    sudo systemctl restart cardano-node

## 4. Verify everything looks right

After restart, verify the original numbers looked at.

     cardano-cli conway query kes-period-info --mainnet --op-cert-file $NODE_HOME/node.cert

If they're more than 1 apart, roll back the counter. 

    "qKesNodeStateOperationalCertificateNumber": 3,
    "qKesOnDiskOperationalCertificateNumber": 5, // Needs to be 4

## 5. Rollback counter

On the Air Gapped machine:

    cardano-cli node new-counter \
        --cold-verification-key-file node.vkey \
        --counter-value 4 \
        --operational-certificate-issue-counter-file node.counter

Now repeat steps 3 and 4 to make a new node.cert. 