This guide explains how to download the result file (CSV) from your data science environment

# Option 1

The easiest way is to download files from Jupyter notebook as shown below.

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/57.png)

# Option 2

Alternatively, you can download the via SSH/SCP. For this you will need to install an SSH client, such as [WinSCP](https://winscp.net/eng/download.php) or [CyberDuck](https://cyberduck.io/).

After installation, set a new password on your VM for simplicities sake.

**Note**: Your password choice has to follow a certain format accepted by Azure e.g.: _P@assword03\*_

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/36.png)

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/37.png)

In the following we'll use WinSCP: Open **Winscp** and go the first &#39;login menu&#39; as shown below. Click on &quot;Login&quot;. Make sure you downloaded the zip file &quot; **myPrivateChallenge.zip**&quot; from the Data Science platform [http://datascience.cognistreamer.com/](http://datascience.cognistreamer.com/) and choose the directory with the zip file on the left side. On the right side you will connect to your VM (`CubeInaBox-CPUxxGb`).

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/38.png)

Type the following information related to your Linux VM (CubeInaBox):

**Hostname:** Type your VM&#39;s CubeInaBox public IP:

**User Name:** Type _ubuntu_

**Password:** Type the password you chose in previous steps.

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/39.png)

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/40.png)

The mapping drive from your local machine to your Linux directory is done. You can see your mapping from your laptop (left side) to your Linux VM (right side)

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/41.png)

Type the ODC application path (`/opt/odc/notebooks`) as shown below: 

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/42.png)

Download results (CSV file) from the VM to your laptop

Your result will be stored in **&#39;/opt/odc/notebooks&#39;** automatically once you finish your work on the &quot; **Getting started.ipynb&quot;** notebook. Just &quot;drag and drop&quot; it from the right side (your Linux VM) to the left side (your own laptop&#39;s desired directory) and submit it to the Data Science platform: [http://datascience.cognistreamer.com/](http://datascience.cognistreamer.com/)

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/44.png)