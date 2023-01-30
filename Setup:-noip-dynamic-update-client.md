    wget https://dmej8g5cpdyqd.cloudfront.net/downloads/noip-duc_3.0.0-beta.5.tar.gz
    tar xf noip-duc_3.0.0-beta.5.tar.gz
    cd noip-duc_3.0.0-beta.5
    curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
    sudo apt install cargo
    cargo build --release

If you encounter an error here, you might need to restart your shell. See the following warning from the Rust installer:

To get started you may need to restart your current shell.
This would reload your PATH environment variable to include
Cargo’s bin directory ($HOME/.cargo/bin).

To configure your current shell, run:
source “$HOME/.cargo/env”

    sudo cp target/release/noip-duc /usr/local/bin

Usage: Username is **NOT** email

    noip-duc [OPTIONS] --username <USERNAME> --password <PASSWORD>

Example:

    noip-duc -g myhostname.ddns.net -u username -p password

Please edit the /debian/service file and change line 7 to:

    ExecStart=/usr/local/bin/noip-duc

Copy the service

    sudo cp debian/service /etc/systemd/system/noip-duc.service

Create and edit the file /etc/default/noip-duc

    NOIP_USERNAME=myusername
    NOIP_PASSWORD=mypassword
    NOIP_HOSTNAMES=example.ddns.net,exampledomain.com,noiptest.redirectme.net

Then:

    sudo systemctl daemon-reload

    sudo systemctl enable noip-duc

    sudo systemctl start noip-duc

    sudo systemctl status noip-duc

To check for errors:

    journalctl -xeu noip-duc.service

Adapted from:

https://www.noip.com/support/knowledgebase/install-linux-3-x-dynamic-update-client-duc/

https://www.noip.com/support/knowledgebase/running-linux-duc-v3-0-startup-2/