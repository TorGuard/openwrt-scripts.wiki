# Welcome to TorGuard's Openwrt scripts Wiki
![OpenWRT Logo](https://raw.githubusercontent.com/openwrt/openwrt/master/logo.svg)

## FAQ (Frequently Asked Questions)
![FAQ (Frequently Asked Questions)](https://i.ibb.co/crWpzmM/faq.png)

### How to get source

- #### download with git
  ```shell
  git clone https://github.com/TorGuard/openwrt-scripts.git
  ```
  - ##### Update already existing git sources
    ```shell
    # cd into directory of your sources
    cd openwrt-scripts

    # fetch and download latest release, use git -f to enforce overwrite
    git fetch
    git pull
    ```
  - ##### download zip/tar.gz
    - Download zip/tar.gz ([tags](https://github.com/TorGuard/openwrt-scripts/tags)/[releases](https://github.com/TorGuard/openwrt-scripts/releases))

### How to install torguard openwrt-scripts
1. ssh to your router: `ssh root@yourRoutersIP`
1. Download tginstall script and run it
   - with wget 
      1. Download tginstall `wget -O /usr/bin/tginstall https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginstall`
      1. Run tginstall `chmod +x /usr/bin/tginstall && tginstall`
   - or with curl
      1. Download `curl -o /usr/bin/tginstall https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginstall`
      1. Run tginstall `chmod +x /usr/bin/tginstall && tginstall`

Finished, you should be connected now

### How to configure timeoutfix
If you use configs/server which has expiration of 15 minutes, you can enable other solutions like crontab, default tginstall is using /etc/init.d/tgapi as service.
By default, timeoutfix is enabled, here is how you can enable/disable timeoutfix:

ℹ️ - If timeoutfix is enabled by /etc/config/torguard, then tgapi will be enable on boot and will be started automatically.
- valid values
  - for enabled:  1/y/Y
  - for disabled: 0/n/N

#### how to disable timeoutfix
1. `uci set torguard.@wireguard_tg0[0].timeoutfix='0'`
1. `uci commit torguard`

#### how to enable timeoutfix
1. `uci set torguard.@wireguard_tg0[0].timeoutfix='1'`
1. `uci commit torguard`

### How can I manually upgrade/download my scripts?
1. Download scripts
   - with curl
     ```shell
     curl -o /usr/bin/tginstall https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginstall
     curl -o /usr/bin/tginit https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginit
     curl -o /usr/bin/tginit-uci-basic https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginit-uci-basic
     ```
   - with wget
     ```shell
     wget --no-check-certificate -O /usr/bin/tginstall https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginstall
     wget --no-check-certificate -O /usr/bin/tginit https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginit
     wget --no-check-certificate -O /usr/bin/tginit-uci-basic https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginit-uci-basic
1. make scripts executable: `chmod +x /usr/bin/tginit /usr/bin/tginit-uci-basic /usr/bin/tginstall`

### How can I change my torguard server ip?
After script finishes and you entered your credentials you should be connected. If you want to change server IP to some other (like dedicated), run:
```shell
# set your torguard server IP in this example to 173.244.200.119
uci set torguard.@wireguard_tg0[0].endpoint_host='173.244.200.119'

# commit and save changes
uci commit torguard
```
Each run of [tginstall](https://github.com/TorGuard/openwrt-scripts/blob/master/usr/bin/tginstall) script will connect to changed IP as well as on each run it will use new fresh created keypairs as well as it would update wireguard to latest version if available.
- Run install script `tginstall`

Wireguard will stay connected as long as your ISP connection is not dropped or torguard makes some mistake. [tginstall](https://github.com/TorGuard/openwrt-scripts/blob/master/usr/bin/tginstall) can be used with crontab and is configurable. For additional info, please check [github's project page](https://github.com/TorGuard/openwrt-scripts).

### How to configure existing torguard configuration

Configuration file path: `/etc/config/torguard`

- #### How to show torguard configuration
  - Show full torguard config:      	`uci show torguard`
  - Show only default server:       	`uci show torguard.@wireguard_tg0[0]`

- #### How to set your torguard wireguard interface configs
  - Set/edit/change server:            	`uci set torguard.@wireguard_tg0[0].endpoint_host='173.244.200.119'`
  - Set/edit/change description:       	`uci set torguard.@wireguard_tg0[0].description='wg0 (TorGuard)'`
  - Set/edit/change allowed ips:       	`uci set torguard.@wireguard_tg0[0].allowed_ips='0.0.0.0/0'`
  - Set/edit/change endpoint port:     	`uci set torguard.@wireguard_tg0[0].endpoint_port='1443'`
  - Set/edit/change keepalive:         	`uci set torguard.@wireguard_tg0[0].persistent_keepalive='25'`
  - Set/edit/change route allowed ip's:	`uci set torguard.@wireguard_tg0[0].route_allowed_ips='1'`
  - Set/edit/change timeoutfix:                       `uci set torguard.@wireguard_tg0[-1].timeoutfix='1'`
  - Set/edit/change upgrade dependencies on each run: `uci set torguard.@wireguard_tg0[-1].upgrade='0'`
  - Remove allowed ips list entry:     	`uci del_list torguard.@wireguard_tg0[0].allowed_ips='0.0.0.0/0'`
  - Add additional allowed ips:        	`uci add_list torguard.@wireguard_tg0[0].allowed_ips='0.0.0.0/0'`

- #### TorGuard Whitelabel/Whiteliste wireguard keys
  - Set/edit/change Whitelabeled Private Key:         `uci set torguard.@wireguard_tg0[-1].tgprivkey='AAAABBBBCCCCDDDDEEEEFFFFGGGGHHHHIIIIJJJJLLL='`
  - Set/edit/change Whitelabel API Pubkey:            `uci set torguard.@wireguard_tg0[-1].wgapipubkey='AAAABBBBCCCCDDDDEEEEFFFFGGGGHHHHIIIIJJJJLLL%3D'`

- #### After changing value with uci, you have to commit changes
  - Commit changes:                 	`uci commit torguard`

### How to reset/recreate config 
  Removing/renaming of file /etc/config/torguard will cause tginstall to run initial setup and ask for credentials and torguards's whitelabeld private key
  1. rename torguard config file `mv -f /etc/config/torguard /etc/config/torguard.bkp`
  1. Run `tginstall`

### How to get around 15 Min. timeout

- #### Method A: keep it valid manually
  - script will run in an endless loop waiting by default for [60 seconds (1 minutes)](https://github.com/TorGuard/openwrt-scripts/blob/32063c6746b0fe9aac58894a24999d8fca4c1723/usr/bin/tginit#L157) which will keep your connection valid.

  - If it expired due to your ISP being offline (you know it if your handshake is present but internet does not work), then you can run same script from any pc or any device as well as you can open the URL in that script in a browser which would immediately activate expired connection without any wireguard config edits or network restart.

  - you can use any PC/Device to activate it, regardless in which in network, it only has to be able to have access to the internet.
    ```shell
    tgapitest
    ```

    ℹ️ - _you do not have to run tgapitest from device on which you connect, this can be any device which is connected to the internet_

- #### Method B: activate a service, run automatically on a router
  `/etc/init.d/tgapi` is created by [tginit](https://github.com/TorGuard/openwrt-scripts/blob/master/usr/bin/tginit) script and is very simple script just starting tgapitest as a service. Please extend service file to your needs, it has only start part which is enough at current point.
  ```shell
  /etc/init.d/tgapi enable
  /etc/init.d/tgapi start
  ```

- #### Method C: use some other apps on openwrt like luci-app-ddns
  Other tools used on any other device or your current router could be used to run command from tgapi. If you decide to use as example luci-app-ddns which you can configure how when and over which interface it runs, then you simply have set url for dynamic check of the IP to your API call url from script.

### How to run a service on boot which will keep my config valid

  - Enable and start service with:
    ```shell
    /etc/init.d/tgapi enable
    /etc/init.d/tgapi start
    ```

### How to test my api which was created by tginstall: 
  - To test my api which was created by tginstall, run: `tgapitest`
