### Main
Check out to latest head

    cd $HOME/git/cardano-node
    git pull
    git checkout $(curl -s https://api.github.com/repos/IntersectMBO/cardano-node/releases/latest | jq -r .tag_name)

IF NECESSARY - Update ghc and cabal

    ghcup upgrade
    ghcup install ghc <GHCVersionNumber>
    ghcup set ghc <GHCVersionNumber>
    ghc --version

    ghcup install cabal <CabalVersionNumber>
    ghcup set cabal <CabalVersionNumber>
    cabal --version

Get any new/updated configs - for example

    cd $NODE_HOME/config
    mv config.json config.json.1
    mv alonzo-genesis.json alonzo-genesis.json.1
    mv byron-genesis.json byron-genesis.json.1
    mv conway-genesis.json conway-genesis.json.1
    mv shelley-genesis.json shelley-genesis.json.1
    mv db-sync-config.json db-sync-config.json.1
    mv submit-api-config.json submit-api-config.json.1
    mv peer-snapshot.json peer-snapshot.json.1
    mv checkpoints.json checkpoints.json.1

    wget https://book.play.dev.cardano.org/environments/mainnet/config.json
    wget https://book.play.dev.cardano.org/environments/mainnet/alonzo-genesis.json
    wget https://book.play.dev.cardano.org/environments/mainnet/byron-genesis.json
    wget https://book.play.dev.cardano.org/environments/mainnet/conway-genesis.json
    wget https://book.play.dev.cardano.org/environments/mainnet/shelley-genesis.json
    wget https://book.play.dev.cardano.org/environments/mainnet/db-sync-config.json
    wget https://book.play.dev.cardano.org/environments/mainnet/submit-api-config.json
    wget https://book.play.dev.cardano.org/environments/mainnet/checkpoints.json
    wget https://book.play.dev.cardano.org/environments/mainnet/peer-snapshot.json


Rebuild cardano

    cd $HOME/git/cardano-node
    cabal update
    cabal build cardano-node cardano-cli

Shut down cardano-node, Copy new binaries to replace the old ones and Start cardano-node.

    sudo systemctl stop cardano-node.service
    sudo cp -p "$(./scripts/bin-path.sh cardano-node)" /usr/local/bin/cardano-node
    sudo cp -p "$(./scripts/bin-path.sh cardano-cli)" /usr/local/bin/cardano-cli
    cardano-node --version
    cardano-cli --version
    sudo systemctl start cardano-node.service
    
### Secondary
    Get any new configs
    sudo systemctl stop cardano-node.service
    copy cardano-node and cardano-cli from upgraded node to secondary node
    sudo systemctl stop cardano-node.service
    cardano-node --version
    cardano-cli --version
    sudo systemctl start cardano-node.service; clog