Check out to latest head

    cd $HOME/git/cardano-node
    git pull
    git checkout $(curl -s https://api.github.com/repos/input-output-hk/cardano-node/releases/latest | jq -r .tag_name)

IF NECESSARY - Update ghc and cabal

    ghcup upgrade
    ghcup install ghc <GHCVersionNumber>
    ghcup set ghc <GHCVersionNumber>
    ghc --version

    ghcup install cabal <CabalVersionNumber>
    ghcup set cabal <CabalVersionNumber>
    cabal --version

Get any new/updated configs - for example

    cd $NODE_HOME
    mv config.json config.json.1
    mv byron-genesis.json byron-genesis.json.1
    mv shelley-genesis.json shelley-genesis.json.1
    mv alonzo-genesis.json alonzo-genesis.json.1
    wget https://book.world.dev.cardano.org/environments/preview/config.json
    wget https://book.world.dev.cardano.org/environments/preview/byron-genesis.json
    wget https://book.world.dev.cardano.org/environments/preview/shelley-genesis.json
    wget https://book.world.dev.cardano.org/environments/preview/alonzo-genesis.json
    wget https://book.world.dev.cardano.org/environments/preview/db-sync-config.json
    wget https://book.world.dev.cardano.org/environments/preview/submit-api-config.json
    wget https://book.world.dev.cardano.org/environments/preview/conway-genesis.json

Rebuild cardano

    cabal update
    cabal build cardano-node cardano-cli

Shut down cardano-node, Copy new binaries to replace the old ones and Start cardano-node.

    sudo systemctl stop cardano-node.service
    sudo cp -p "$(./scripts/bin-path.sh cardano-node)" /usr/local/bin/cardano-node
    sudo cp -p "$(./scripts/bin-path.sh cardano-cli)" /usr/local/bin/cardano-cli
    cardano-node --version
    cardano-cli --version
    sudo systemctl start cardano-node.service
    