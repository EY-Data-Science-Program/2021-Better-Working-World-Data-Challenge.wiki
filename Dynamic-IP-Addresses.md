Your public IP address may change periodically, e.g. when you reconnect to the internet (e.g. after
restarting your router). This can cause issues with connecting to your _Cube in a Box_, because during setup you we limited access to the Cube VM to your IP address at the time for security reasons.

If you have trouble accessing the environment, make first sure that you are not connected to a VPN. If you still can't connect, follow the steps below.

1. First, determine your new IP address by using
[this service](https://icanhazip.com/) or search the internet for "What's my IP address" to find similar services.
1. Log in to your [Azure portal](https://portal.azure.com) and navigate to the
  _Cube-in-a-Box_ virtual machine.
1. Select **Networking** in the left hand navigation.
1. On the **Inbound port rules** tab you will see a list of rules, click into the
  rules for ports 80, 443 (http, https), 22 (SSH) and AzureNotebooks.

![](images/32.png)

5. Set the value of **Source IP/address/CIDR ranges** to your new IP address,
  then click save.

![](images/33.png)

6. Wait a few seconds and reload your browser minute. 

