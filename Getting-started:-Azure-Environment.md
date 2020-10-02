Follow this guide to set up a _Cube in a Box_ using [Microsoft
Azure](https://azure.microsoft.com/).

**Contents**

1. [Learn about Microsoft Azure (optional)](#learn-about-microsoft-azure)
1. Detailed Instructions

1.0 Connect to your Azure subscription;

1.1 Azure for Students;

1.2 Azure Free account;

2.0 Setting up your SSH key;

2.1 Create your SSH Key;

2.2 Run ARM template (Magic link) in Azure Cloud;

3.0 Plotting your first image in Jupyter;

4.0 Costs on Azure Subscription;

4.1 Costs and credits;

4.2 Shutting down the VM to reduce costs;

4.3 Deleting the solution;

5.0 Dynamic IP addresses.


# Learn about Microsoft Azure

If you are new to Microsoft Azure, the following resources are a great place to
familiarise yourself with the basic concepts.

[Microsoft Learn](https://docs.microsoft.com/en-us/learn/) is a free,
interactive, hands-on training platform that helps developing technical skills
related to Microsoft products such as Azure.

Training modules are bite-sized and organized by learning path. Different paths
and modules can be selected by choosing a role, such as [data
scientist](https://docs.microsoft.com/en-us/learn/browse/?roles=data-scientist&resource_type=learning%20path).

These paths are also a good start to prepare for certifications, such as the
[Azure Data Scientist
Associate](https://docs.microsoft.com/en-us/learn/certifications/azure-data-scientist).

Modules take between 30 minutes to two hours to complete. The learning paths
are a collection of modules. We recommend to skip those that are not of
interest.

Here is the full [list of learning paths, recommended for aspiring Data
Scientists](https://docs.microsoft.com/en-us/learn/browse/?roles=data-scientist&resource_type=learning%20path).
One learning path of special interest is the [Foundations of data
science](https://docs.microsoft.com/en-us/learn/paths/foundations-data-science/).
In addition, we recommend to cherry-pick modules from the [Azure Fundamentals
path](https://docs.microsoft.com/en-us/learn/paths/azure-fundamentals/), such
as:

* [Introduction to Azure](https://docs.microsoft.com/en-us/learn/modules/welcome-to-azure/)
* [Create an Azure Account](https://docs.microsoft.com/en-us/learn/modules/create-an-azure-account/)
* [Core Cloud Services - Manage services with the Azure portal](https://docs.microsoft.com/en-us/learn/modules/tour-azure-portal/) (1h)
* [Introduction to Azure virtual machines](https://docs.microsoft.com/en-us/learn/modules/intro-to-azure-virtual-machines/) (1h)

And finally we recommend to take the module on [cost optimization and
budgets](https://docs.microsoft.com/en-gb/learn/modules/analyze-costs-create-budgets-azure-cost-management/).
Setting up budget alerts early is crucial to make sure to stay within budget.


# Detailed Instructions:


## 1. Connect to your Azure subscription.

Link: [https://portal.azure.com](https://portal.azure.com/)

Note: You can use multiple Azure subscription if you have it. 


 
### 1.1 Azure for Students:

That&#39;s the default Microsoft plan for students. You will have free credits (your school email address or your school verification code will be required).

[https://azure.microsoft.com/en-au/free/students/](https://azure.microsoft.com/en-au/free/students/)

 
### 1.2 Azure Free account.:

If you don&#39;t have the student credentials and EY subscription (1.1 and 1.2) you can get a free Azure subscription.

_Note:_ _that your credit card number will be required by following the Microsoft agreement through the process (see Microsoft policy and agreement through the link below).

By using this option, you will receive $200 of credits. Also, once you reach it your subscription will be automatically disabled by Microsoft. **Make sure you don&#39;t activate &quot;pay as you go&quot; option**. If you do it, you will be responsible for your own credit costs/ spending.

[https://azure.microsoft.com/en-us/free/](https://azure.microsoft.com/en-us/free/)

_Note:_ _You will need a Microsoft email account (Hotmail/ outlook). Below are the benefits. You will only be charged if you choose to upgrade it to &quot;Pay as you Go&quot;. Below are the benefits of Free subscription (as mentioned above). Make sure you read the Azure Free account FAQ:_ [https://azure.microsoft.com/en-au/free/free-account-faq/](https://azure.microsoft.com/en-au/free/free-account-faq/)

![](images/5.png)

## 2.0 Setting up your SSH key

Once you are connected to your Azure Portal ([www.portal.azure.com](http://www.portal.azure.com/)), follow the steps below to set up your SSH key.

_Note:_ _Given the audience &quot;Windows - End -User&quot; might not be familiar with Azure CLI (Command Line interface) with AZ commands and Linux/ bash I I&#39;ll showing it in Azure Portal given it&#39;s more friendly interface for whom is not a developer. In my tests I&#39;ve used Azure CLI as well, however if I add both it will be too long document, so I&#39;ll opt to focus in a simpler in a friendly interface such as Azure Portal._

You can create the SSH key following the instructions here using different ways:[_https://docs.microsoft.com/en-us/azure/virtual-machines/ssh-keys-portal_](https://docs.microsoft.com/en-us/azure/virtual-machines/ssh-keys-portal) _. The example below shows one of many ways to create it (using Azure Portal):_

### 2.1 Create your SSH Key:

Type SSH in the Search bar (top) and then choose SSH Key service (Marketplace).

![](images/6.png)

In SSH Key screen, click in &quot; **Create**&quot;.

![](images/7.png)

You will be directed to the following screen.

![](images/8.png)

1. Subscription: The &#39;Subscription&#39; field is going to change depending on the type of subscription you are using. It will appear &quot;Azure for Students&quot; (For Azure for Students subscription), &quot;Visual Studio Professional Subscription&quot; (for EY Azure subscription) or &quot;Free&quot; for Azure Free account.
2. Resource group:Understand &#39;Resource group&#39; as a container (or folder) that will comprise your cube-in-a-box-solution once you deploy it by following the next steps.

- Click in &quot; **Create new&quot; button** in the _Resource group_ tab.
- Type &#39;_cubeinbo_x&#39; and then click in &quot; **OK**&quot;:

1. Region: That should be a logical decision. If you are in Australia the preferable locations should be &quot;Australia East (Sydney)&quot; or &quot;Australia Southeast (Melbourne)&quot;. This will be the region where your cube-in-box solution will be deployed (datacentre). The closer the region the faster the connection (short distance = less network latency).

Because I am in Sydney, I choose &quot;_Australia East_&quot;. E.g.: If you are in Melbourne you could choose &quot;_Australia Southeast_&quot;.

1. Key Pair name: Type &quot;_mycube_&quot;
2. SSH public key source: &quot;Generate new Key Pair&quot; (choose this option).
3. Click **&quot;Review + Create&quot;** button, as below:

![](images/9.png)

1. The validation screen will appear. Click in &quot; **Create**&quot; button, as below:

![](images/10.png)

1. Click in &quot; **Download Private Key and Create Resource**&quot;, as below:

![](images/11.png)

1. Once the deploy is complete (it should take about 10 seconds), click in &quot; **Go to Resource**&quot;:

![](images/12.png)

1. In &quot; **Public Key**&quot; (right side of the main panel of information, below &quot;Name&quot; record – see screenshot below), hover the mouse over the &quot;Public Key&quot;. A small icon will appear. Click on it and then it will copy the SSH key (format - as sample below), and you should paste it in a _notepad_ or _word_ document temporarily.

_Note:__ **This is your SSH Key.** _ _It&#39;s private/confidential, and you will need to use it when you deploy cube in box in the next steps. Below is a dummy example of the SSH key that you should copy (it will be way longer than this one):_

| E.g. **SSH Key** dummy: &#39;ssh-rsa vbi45Ck….n…..Ygm/uU94c23prM0= generated-by-azure&#39;;
 |
| --- |

![](images/13.png)

### 2.2 Run ARM template (Magic link) in Azure Cloud

Now you should be prepared to run your **ARM template (Magic link)** in Azure Cloud. Follow the next steps to deploy it.

Go to the same Git repository (readme file) and click in &quot; **Deploy to Azure**&quot;, as below. That&#39;s the ARM Template link (magic link) which contain the infrastructure that will be deployed for Cube-in-a-box. The link below contains the Source-Code repository.

[https://github.com/codeindulgence/cube-in-a-box-dea.git](https://github.com/codeindulgence/cube-in-a-box-dea.git)


![](images/14.png)

Click in &quot;Deploy to Azure&quot;. This will launch the deployment. However, you will need to pass the parameters needed as reference to feed the deployment automated (I mark those in &quot;yellow&quot; and described in detail below:

![](images/15.png)

1. **Resource Group:** Choose the resource group that you created in the step 2.4 (&#39;cubeinbox&#39;)
2. **Region:** It&#39;s going to be the region you choose in the step 2.4 on this manual when you created the Resource Group. (&#39;_Australia East&#39;_)
3. **SSH Key:** Is the key created in step 1. Paste the whole SSH key in this field that was generate in the step 2.8 of this manual.

E.g SSH Key dummy: &#39;ssh-rsa vbk….n…..Ygm/uUcpjarM0= generated-by-azure&#39;;


1. **Instance Type:** You can choose 16Gb (Small VM) or 56Gb (large VM). _Note:_ _The larger value is going to spend more credits._
2. **SecretPassword:** Type: \&lt;choose your own secure password\&gt; (that&#39;s going to be your Jupyter password that you are going to use in the latest step to be able to launch Jupyter.
3. **My IP:** It must be your laptop&#39;s IP. Paste here your local IP address.

_Note:_ _If you don&#39;t know your IP (don&#39;t worry), just type in Google &quot;My IP&quot;, as below, or use this website:_ [https://www.whatismyip.com/](https://www.whatismyip.com/)

![](images/16.png)

1. Once you populated everything accordingly as explained above, then click in &quot; **Review + Create**&quot; button.

The validation screen will come up. Then, click in &quot; **Create**&quot; button (bottom left):

![](images/17.png)

The ARM template deployment will start, as below. Go and grab a tea or coffee. The deployment will take **10-15 mins** to complete.

_Note:_ _During this time, the following will be created: Virtual Machine (VM), internal boot disks, external disks, storage, network interface, public-ip, Network Security Group (NSG) - firewall, virtual network, SSH Key. Before cloud technology exists, this would take days or weeks!_

![](images/18.png)

After approximately 10-15 mins (it will depend on the region you are deploying) the ARM deployment (magic link) should complete, and then you will be able to see the &quot;cube in a box&quot; deployed successfully as per example below.

Click in &quot; **Go to Resource Group**&quot; and you will be able to see the complete solution (whole infrastructure and the VM) for **cubeinbox** :

![](images/19.png)

![](images/20.png)

_Note:_ _After clicking this button, the Resource Group &quot;cubeinbox&quot; will be launched with all the solution deployed:_

![](images/21.png)

## 3.0 Plotting your first image in Jupyter

Still in the same screen, get the VM public IP by clicking in the VM (Virtual Machine – Type) &#39; **CubeInaBoxCPUXX**&#39;. Copy the Public IP and paste it in your browser (I&#39;m using Chrome):

![](images/22.png)

Deployment is done! Once you paste the **Public IP** address in your **browser** you will be able to launch Jupyter. Type the password (the one you choose on the step 7) and the below screen will come up and you can click in the notebook and run it as below:

![](images/23.png)

![](images/24.png)

You are going to see the notebook and you can run it (shift + enter) over the command line.

![](images/25.png)

**IMPORTANT** : Please see Section 4 on how to **shut down your VM to prevent extra credits from being subtracted** when not in use.

## 4.0 Costs on Azure Subscription:

### 4.1 Costs and credits

Analysis: The amount of credits that is going to be charged will depend on the number of files you will download to the storage and compute (processing/ usage).

You can use Azure Pricing calculator to estimate the cost of the VM you choose based on your usage. It&#39;s going to depend of every single person. [https://azure.microsoft.com/en-au/pricing/calculator/](https://azure.microsoft.com/en-au/pricing/calculator/). You should manage your credits on how to use it wisely.

If your subscription achieves your limit of credits you will receive the follow message in your email.

![](images/26.png)

If you have a Development or Production subscription you probably don&#39;t need to worry about optimizing your spending, so you may not need to delete the infrastructure resources that you created.

### 4.2 Shutting down the VM to reduce costs

We might also not want to deploy the solution every single time. In that case you can just go to the VM and click in &quot; **stop**&quot; and it will shut down your VM saving you to get charged with the underline spending/ infrastructure costs.

![](images/27.png)

### 4.3 Deleting the solution

To delete the solution, follow the steps below (recommended for who is using his &quot;own&quot; credit card and activate a subscription &quot;pay as you go&quot; or if you have a EY subscription and don&#39;t want to spend your credits overnight:

Deleting your solution (deployment):

Once you finish all your work make sure you delete your solution to avoid consume your Azure Credits ($$) unnecessarily. You can always deploy the solution again.

To delete the solution, go to the Resource Group &quot; **Cubeinbox**&quot; and click in Delete. Then confirm it by paste (or type) the Resource Group name:

![](images/28.png)

![](images/29.png)

![](images/30.png)

![](images/31.png)


## 5.0 Dynamic IP addresses

**For EY only (or other Org. That uses Dynamic IP address):** Because EY network uses dynamic address space for IP allocation (which is good practice) when you restart your EY laptop your IP address might change so your EY laptop might get another IP address. If this happen when you try to reach Jupyter notebook you might get an error and you will need to check if your current IP is the same of the IP address that you used before on in Section 2.2.

For that you will need to choose &quot; **Network**&quot; tab (as below) to change your IP:

Click in every single Network interface as I am showing below (HTTP, HTTPS, SSH and AzureNotebooks) and compare it with your current IP (google your new IP &quot;My IP&quot; as you did on the section 2.2).

If it&#39;s different it means that your laptop has a different IP, so in that case you will need to update your IP. 

![](images/32.png)

Change your IP (1) and save it (2) for every single Network interface (HTTP, HTTPS, SSH and AzureNotebooks) as per the example below. After that you can access your Jupyter notebook through the VM&#39;s public IP as mentioned in Section 3.0:

![](images/33.png)
