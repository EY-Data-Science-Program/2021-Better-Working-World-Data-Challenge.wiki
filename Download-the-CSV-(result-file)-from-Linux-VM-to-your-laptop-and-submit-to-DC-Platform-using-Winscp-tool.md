Download the CSV (result file) from your data science environment

1. The easiest way to download files from Jupyter notebook:

Follow the below steps and download your file:

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/57.png)

2. Alternatively, you can also upload using WinSCP tool. WinSCP facilitates the upload of folders and files by creating a straight mapping from your laptop to the Linux VM (data science environment). If you want to consider this option you should follow the steps below.

    Download **Winscp** tool for windows [https://winscp.net/eng/download.php](https://winscp.net/eng/download.php)

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/35.png)

    Now let&#39;s start mapping your laptop&#39;s drive with your Linux VM, so you can download and upload files easily. In your Azure Portal, reset your password. This will make the mapping from your laptop to the Linux VM easier and we will save a few steps. Set your password and confirm it as below:

- Note: Your password should be in a safe format to be accepted by Azure: E.g.: _P@assword03\*_

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/36.png)

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/37.png)

     Now you are going to setup the mapping from your local drive to the Linux VM directory by using Winscp tool. Open **Winscp** tool you will be directed to the first &#39;login menu&#39; as below. Click in &quot;Login&quot;. Make sure you downloaded the zip file &quot; **myPrivateChallenge.zip**&quot; from the Data Science platform [http://datascience.cognistreamer.com/](http://datascience.cognistreamer.com/) and choose the directory with the zip file on the left side. On the right side you will connect to your linux VM (CubeInaBox-CPUxxGb).

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/38.png)

     Type the following information related to your Linux VM (CubeInaBox):

**Hostname:** Type your VM&#39;s CubeInaBox public IP:

**User Name:** Type _ubuntu_

**Password:** Type the password you chose in previous steps.

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/39.png)

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/40.png)

     The mapping drive from your local machine to your Linux directory is done. You can see your mapping from your laptop (left side) to your Linux VM (right side)

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/41.png)

     Type the ODC application path (&#39; **/opt/odc/notebooks&#39;** ) as below: 

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/42.png)

      Download results (CSV file) from the VM to your laptop

- Your result will be stored in **&#39;/opt/odc/notebooks&#39;** automatically once you finish your work on the &quot; **Getting started.ipnb&quot;** notebook. Just &quot;drag and drop&quot; it from the right side (your Linux VM) to the left side (your own laptop&#39;s desired directory) and submit it to the Data Science platform: [http://datascience.cognistreamer.com/](http://datascience.cognistreamer.com/)

![](https://storagemavmwkpieqzt4.blob.core.windows.net/images/44.png)