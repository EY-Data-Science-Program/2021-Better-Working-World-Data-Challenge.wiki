This section will teach you how to turn off Data Science VM to avoid run out of credits by implementing an auto-shutdown of your VM at specific times, e.g. after your work. This helps you to save credits because VMs that are shut down are not charged on Azure. The time might vary from person to person so we will make it open about the time that works for you but we strongly recommend you to apply that.


## Step 1. In your &#39;Cube InABox&#39; VM click in &#39;Auto-shutdown&#39;:

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/45.png)

## Step 2. Fill in the required details. We suggest 10:00pm as shutdown time. You can always &#39;stop&#39; your VM manually, but if you forget, your VM will be automatically shut down at 10:00pm thereby preventing the machine from running idle and using up your credits unnecessarily. 

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/46.png)

## Note

Don&#39;t forget to start your VM before you start working with it. Also note that the VM's IP address might change after a shutdown, unless your shutdown manually and reserve the IP (which cost a few credits) as shown in item 3 below. Don&#39;t worry if the IP address changes. Just make sure to get use the new IP address (from the &#39;public-ip address&#39; see above) to access the data science environment.