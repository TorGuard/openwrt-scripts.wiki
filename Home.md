
# Welcome to TorGuard's Openwrt scripts Wiki

---

<a href="https://github.com/TorGuard/openwrt-scripts/wiki#faq-frequently-asked-questions"><img src="assets/images/faq.png" width="50"></a>
<a href="https://torguard.net/"><img src="assets/images/torguard-logo.png" width="200"></a>
<a href="https://github.com/openwrt/openwrt"><img src="https://raw.githubusercontent.com/openwrt/openwrt/master/logo.svg" width="200"></a>

---

## ***(Table of Contents)***
- [Welcome to TorGuard's Openwrt scripts Wiki](#welcome-to-torguards-openwrt-scripts-wiki)
  - [***(Table of Contents)***](#table-of-contents)
  - [FAQ (Frequently Asked Questions)](#faq-frequently-asked-questions)
    - [How to get sources](#how-to-get-sources)
      - [download with git](#download-with-git)
        - [Update already existing git sources](#update-already-existing-git-sources)
      - [download zip/tar.gz](#download-ziptargz)
    - [How to install torguard openwrt-scripts](#how-to-install-torguard-openwrt-scripts)
    - [How to uninstall](#how-to-uninstall)
    - [How to configure apifix](#how-to-configure-apifix)
      - [how to disable apifix](#how-to-disable-apifix)
      - [how to enable apifix](#how-to-enable-apifix)
    - [How to configure apifixtimeout](#how-to-configure-apifixtimeout)
    - [How can I manually upgrade/download my scripts](#how-can-i-manually-upgradedownload-my-scripts)
      - [Method A - with tgupgrade](#method-a---with-tgupgrade)
      - [Method B - manually](#method-b---manually)
    - [How can I change my torguard server ip](#how-can-i-change-my-torguard-server-ip)
    - [How to configure existing torguard configuration](#how-to-configure-existing-torguard-configuration)
      - [How to show torguard configuration](#how-to-show-torguard-configuration)
      - [How to set your torguard wireguard interface configs](#how-to-set-your-torguard-wireguard-interface-configs)
      - [TorGuard Whitelabel/Whitelisted wireguard keys](#torguard-whitelabelwhitelisted-wireguard-keys)
      - [After changing value with uci, you have to commit changes](#after-changing-value-with-uci-you-have-to-commit-changes)
    - [How to reset/recreate config](#how-to-resetrecreate-config)
    - [How to get around 15 Min. timeout](#how-to-get-around-15-min-timeout)
      - [Method A: keep it valid manually](#method-a-keep-it-valid-manually)
      - [Method B: activate a service, run automatically on a router](#method-b-activate-a-service-run-automatically-on-a-router)
      - [Method C: use some other apps on openwrt like luci-app-ddns](#method-c-use-some-other-apps-on-openwrt-like-luci-app-ddns)
    - [How to run a service on boot which will keep my config valid](#how-to-run-a-service-on-boot-which-will-keep-my-config-valid)
    - [How to test my api which was created by tginstall](#how-to-test-my-api-which-was-created-by-tginstall)

## FAQ (Frequently Asked Questions)

### How to get sources

#### download with git

```shell
git clone https://github.com/TorGuard/openwrt-scripts.git
```

##### Update already existing git sources

```shell
# cd into directory of your sources
cd openwrt-scripts

# fetch and download latest release, use git -f to enforce overwrite
git fetch
git pull
```

#### download zip/tar.gz

Download zip/tar.gz ([tags](https://github.com/TorGuard/openwrt-scripts/tags)/[releases](https://github.com/TorGuard/openwrt-scripts/releases))

### How to install torguard openwrt-scripts

1. ssh to your router:

   ```shell
   ssh root@yourRoutersIP
   ```

1. Download tginstall script and run it
   - with wget
     1. Download tginstall

         ```shell
         wget -O /usr/bin/tginstall https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginstall
         ```

     1. Run tginstall

        ```shell
        chmod +x /usr/bin/tginstall && tginstall
        ```

   - or with curl

     1. Download

        ```shell
        curl -o /usr/bin/tginstall https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginstall
        ```

     1. Run tginstall

        ```shell
        chmod +x /usr/bin/tginstall && tginstall
        ```

Finished, you should be connected now

### How to uninstall

_By default, script will not remove /etc/config/torguard, to enable it, set UNINSTALLCONFIGS var tor to 1 in file /usr/bin/tguninstall_

1. Run

   ```shell
   tguninstall
   ```

### How to configure apifix

If you use configs/server which has expiration of 15 minutes, you can enable other solutions like crontab, default tginstall is using /etc/init.d/tgapi as service.
By default, apifix is enabled, here is how you can enable/disable apifix:

ℹ️ - _If apifix is enabled by /etc/config/torguard, then tgapi will be enable on boot and will be started automatically._

- valid values
  - for enabled:  1/y/Y
  - for disabled: 0/n/N

#### how to disable apifix

1. Disable API fix (_15 minute timeout fix_)

   ```shell
   uci set torguard.@wireguard_tg0[-1].apifix='0'
   ```

1. Save/Commit changes

   ```shell
   uci commit torguard
   ```

#### how to enable apifix

1. Enable API fix (_15 minute timeout fix_)

   ```shell
   uci set torguard.@wireguard_tg0[-1].apifix='1'
   ```

1. Save/Commit changes

   ```shell
   uci commit torguard
   ```

### How to configure apifixtimeout

1. Set API fix script to run every 60 seconds
   _you can specify with s for seconds, m for minutes, h for hours. Example for 5 minutes: 5m_

   ```shell
   uci set torguard.@wireguard_tg0[-1].apifixtimeout='60'
   ```

1. Save/Commit changes

   ```shell
   uci commit torguard
   ```

### How can I manually upgrade/download my scripts

#### Method A - with tgupgrade

1. Run:

   ```shell
   tgupgrade
   ```

#### Method B - manually

1. Download scripts
   - with curl

     ```shell
     # Download/Upgrade tginstall
     curl -o /usr/bin/tginstall https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginstall
     # Download/Upgrade tginit
     curl -o /usr/bin/tginit https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginit
     # Download/Upgrade tginit-uci-basic
     curl -o /usr/bin/tginit-uci-basic https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginit-uci-basic
     ```

   - with wget

     ```shell
     # Download/Upgrade tginstall
     wget --no-check-certificate -O /usr/bin/tginstall https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginstall
     # Download/Upgrade tginit
     wget --no-check-certificate -O /usr/bin/tginit https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginit
     # Download/Upgrade tginit-uci-basic
     wget --no-check-certificate -O /usr/bin/tginit-uci-basic https://raw.githubusercontent.com/TorGuard/openwrt-scripts/master/usr/bin/tginit-uci-basic
     ```

1. make scripts executable:

   ```shell
   chmod +x /usr/bin/tginit /usr/bin/tginit-uci-basic /usr/bin/tginstall
   ```

### How can I change my torguard server ip

After script finishes and you entered your credentials you should be connected. If you want to change server IP to some other (like dedicated), run:

```shell
# set your torguard server IP in this example to 173.244.200.119
uci set torguard.@wireguard_tg0[0].endpoint_host='173.244.200.119'

# commit and save changes
uci commit torguard
```

Each run of [tginstall](https://github.com/TorGuard/openwrt-scripts/blob/master/usr/bin/tginstall) script will connect to changed IP as well as on each run it will use new fresh created keypairs as well as it would update wireguard to latest version if available.

- Run install script

  ```shell
  tginstall
  ```

Wireguard will stay connected as long as your ISP connection is not dropped or torguard makes some mistake. [tginstall](https://github.com/TorGuard/openwrt-scripts/blob/master/usr/bin/tginstall) can be used with crontab and is configurable. For additional info, please check [github's project page](https://github.com/TorGuard/openwrt-scripts).

### How to configure existing torguard configuration

Configuration file path: `/etc/config/torguard`

#### How to show torguard configuration

- Show full torguard config:

  ```shell
  uci show torguard
  ```

- Show only default server:

  ```shell
  uci show torguard.@wireguard_tg0[0]
  ```

#### How to set your torguard wireguard interface configs

- Set/edit/change server:

  ```shell
  uci set torguard.@wireguard_tg0[0].endpoint_host='173.244.200.119'
  ```

- Set/edit/change description:

  ```shell
  uci set torguard.@wireguard_tg0[0].description='wg0 (TorGuard)'
  ```

- Set/edit/change allowed ips:

  ```shell
  uci set torguard.@wireguard_tg0[0].allowed_ips='0.0.0.0/0'
  ```

- Set/edit/change endpoint port:

  ```shell
  uci set torguard.@wireguard_tg0[0].endpoint_port='1443'
  ```

- Set/edit/change keepalive:

  ```shell
  uci set torguard.@wireguard_tg0[0].persistent_keepalive='25'
  ```

- Set/edit/change route allowed ip's:

  ```shell
  uci set torguard.@wireguard_tg0[0].route_allowed_ips='1'
  ```

- Set/edit/change upgrade dependencies on each run:

  ```shell
  uci set torguard.@wireguard_tg0[-1].upgrade='0'
  ```

- Remove allowed ips list entry:

  ```shell
  uci del_list torguard.@wireguard_tg0[0].allowed_ips='0.0.0.0/0'
  ```

- Add additional allowed ips:

  ```shell
  uci add_list torguard.@wireguard_tg0[0].allowed_ips='0.0.0.0/0'
  ```

#### TorGuard Whitelabel/Whitelisted wireguard keys

- Set/edit/change Whitelabeled Private Key:

  ```shell
  uci set torguard.@wireguard_tg0[-1].tgprivkey='AAAABBBBCCCCDDDDEEEEFFFFGGGGHHHHIIIIJJJJLLL='
  ```

- Set/edit/change Whitelabel API Pubkey:

  ```shell
  uci set torguard.@wireguard_tg0[-1].wgapipubkey='AAAABBBBCCCCDDDDEEEEFFFFGGGGHHHHIIIIJJJJLLL%3D'
  ```

#### After changing value with uci, you have to commit changes

- Commit changes:

  ```shell
  uci commit torguard
  ```

### How to reset/recreate config

  Removing/renaming of file /etc/config/torguard will cause tginstall to run initial setup and ask for credentials and torguards's whitelabeld private key

  1. rename torguard config file

     ```shell
     mv -f /etc/config/torguard /etc/config/torguard.bkp
     ```

  1. Run

     ```shell
     tginstall
     ```

### How to get around 15 Min. timeout

#### Method A: keep it valid manually

- script will run in an endless loop waiting by default for 60 seconds (1 minutes) which will keep your connection valid.
- If it expired due to your ISP being offline (you know it if your handshake is present but internet does not work), then you can run same script from any pc or any device as well as you can open the URL in that script in a browser which would immediately activate expired connection without any wireguard config edits or network restart.
- you can use any PC/Device to activate it, regardless in which in network, it only has to be able to have access to the internet.

  ```shell
  tgapitest
  ```

  ℹ️ - _you do not have to run tgapitest from device on which you connect, this can be any device which is connected to the internet_

#### Method B: activate a service, run automatically on a router

`/etc/init.d/tgapi` is created by [tginit](https://github.com/TorGuard/openwrt-scripts/blob/master/usr/bin/tginit) script and is very simple script just starting tgapitest as a service. Please extend service file to your needs, it has only start part which is enough at current point.

```shell
/etc/init.d/tgapi enable
/etc/init.d/tgapi start
```

#### Method C: use some other apps on openwrt like luci-app-ddns

Other tools used on any other device or your current router could be used to run command from tgapi. If you decide to use as example luci-app-ddns which you can configure how when and over which interface it runs, then you simply have set url for dynamic check of the IP to your API call url from script.

### How to run a service on boot which will keep my config valid

- Enable and start service with:

  ```shell
  /etc/init.d/tgapi enable
  /etc/init.d/tgapi start
  ```

### How to test my api which was created by tginstall

- To test my api which was created by tginstall, run:

  ```shell
  tgapitest
  ```
