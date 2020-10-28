Depending on your network or ISP, the public IP address of your device may
change periodically, or when you reconnect to the internet (e.g. after
restarting), or when you are connected through 'EY Remote Connect', his can cause an issue with connecting to your _Cube in a Box_.

Make sure you are not connected to the 'EY Remote Connect'.  If still you can't connect to Jupyter follow the steps below:

During setup you were prompted for your current IP address. This is used to
specify from which IP addresses the server can be connected; limiting who can
connect to your _Cube_.

So if your IP _does_ change, you won't be able to load Jupyter in your browser.

Find out your new IP address in your computer's network settings, or click
[here](https://icanhazip.com/), then follow the below steps for
[Azure](#azure) or [AWS (TBC)](#aws).

## Azure
1. Log in to your [Azure portal](https://portal.azure.com) and navigate to the
  _Cube-in-a-Box_ virtual machine.

2. Select **Networking** in the left hand navigation.

3. On the **Inbound port rules** tab you will see a list of rules, click into the
  rules for ports 80, 443 (http, https), 22 (SSH) and AzureNotebooks.

![](images/32.png)

4. Set the value of **Source IP/address/CIDR ranges** to your new IP address,
  then click save.

![](images/33.png)

5. Reload your Jupyter. It may take a minute or so to work.


