Follow this guide to set up a data science environment using [Microsoft
Azure](https://azure.microsoft.com/).

**Contents**

1. [Learn about Microsoft Azure](#learn-about-microsoft-azure)
1. [Setting up an account](#setting-up-an-account)
1. [Creating an SSH key](#creating-an-ssh-key)
1. [Deploy data science environment](#Deploy-the-data-science-environment)
1. [Launch data science environment](./Launch-data-science-environment)
1. [Next steps](#Next-Steps)
1. [FAQ](./FAQ)

# Learn about Microsoft Azure

If you are new to Microsoft Azure, the following resources are a great place to
familiarise yourself with the basic concepts. They are entirely optional, but recommended.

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


# Setting up an account

## Azure for Students

If you are a student you may be eligible to create an account an receive a $100
credit without the need for a credit card!

Head to [Azure for Students](https://azure.microsoft.com/en-au/free/students/)
to find out more.
Access the FAQ to [Azure for Students](https://azure.microsoft.com/en-au/free/free-account-students-faq/) to understand the Student registration process.

## Free Azure account with a credit card

For non-students, you can sign up for a new Azure subscription with a credit
card and receive a US$200 credit.

Head to [Azure free](https://azure.microsoft.com/en-au/free/) to find out more.

_Note: that your credit card number will be required by following the
Microsoft agreement through the process (see Microsoft policy and agreement
through the link below)._

_You won't be charged unless you choose to upgrade. Before the end of your first
30 days, you'll be notified and have the chance to upgrade and start paying
only for the resources you use beyond the free amounts._

https://storagemavmwkpieqzt4.blob.core.windows.net/images/15.png

# Creating an SSH key

Before you can launch the data science environment, you need an SSH key
pair. If you're already familiar with SSH key and how to use them, you can
probably skip this section.

_Note that connecting with SSH isn't required, but may be useful for advanced
usage and technical troubleshooting. However an SSH key is required to create
the environment._

SSH keys are like a special, extra secure password, typically used as the
standard way to authenticate access to Linux servers, like the one used for the
data science environment.

An SSH key has two parts; a public key and a private key. The public key is
given to the server then you use the private key to log in. This way your
secret login information is never actually sent over any network, special
cryptographic algorithms make it work. Cool!

There are a number of methods for creating SSH keys:

* [Using the Azure portal](https://docs.microsoft.com/en-us/azure/virtual-machines/ssh-keys-portal): No need to install anything (courtesy of Azure)
* [Using the command line](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent): Fastest method, uses tools already available on Linux, MacOS, and latest Windows versions (courtesy of GitHub)
* [Using PuTTY and PuTTYGen](https://www.digitalocean.com/docs/droplets/how-to/add-ssh-keys/create-with-putty/): Common for Windows users (courtesy of Digital Ocean)

# Deploy the data science environment

Now you should be prepared to deploy your very own data science environment in Azure
Cloud. Follow the next steps to deploy it.

Make sure you [have an Azure account](#setting-up-an-account) and are logged in
to the [Azure Portal](https://portal.azure.com), then go ahead and click the
link below:

[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FEY-Data-Science-Program%2F2020-bushfire-challenge%2Fmain%2Fcube-in-a-box-dea-azurerm.json)
[![Deploy to Azure](https://aka.ms/deploytoazurebutton)](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2FEY-Data-Science-Program%2F2020-bushfire-challenge%2Fmain%2Fcube-in-a-box-dea-azurerm.json%3Ftoken%3DAAZONZQ6U62MAAZ6M35TSADAERRPU)

This will launch the deployment. You will be prompted for several parameters to
configure your environment (marked in yellow as shown below).

- **Subscription**: This should be automatically set to your current subscription
- **Resource Group**: Logical group name for related resources. Please "create new" so that you can monitor your Azure credit consumption for this specific resource group. We will also be requesting updates on consumption throughout the Private Challenge, so that we can estimate the effort required to solve the challenge
- **Region**: The recommended region is _Australia East_, since that is where the
  data is hosted
- **SSH Key**: This is where you enter your **public** SSH key. It should look
  something like `ssh-rsa xxx.......xxx`
- **Instance Type**: Choose an instance size. _Note that larger instances will use
  more credits_
- **Secret Password**: This is the password you want to use to log in to Jupyter,
  choose something secure and don't forget this password because you will use it when you first login to Jupyter on the item #5 of this guide - Launch data science environment'
- **SSH Location/My IP**: Enter your current internet IP address. You can find it in your
  computer's network settings or services like [Showmyip](https://www.showmyip.com/). With this, access to your VM is limited to your current IP address! See [this post](./Dynamic-IP-Addresses) on what to do should you've been locked out, when your IP has changed.

![](images/15.png)

Once you populated everything accordingly, then click the "Review + Create"
button.

The validation screen will come up. Then, click in " **Create**" button (bottom left):

![](images/17.png)

The ARM template deployment will start, as below. Go and grab a tea or coffee. The deployment will take **10-15 mins** to complete.

_Note:_ _During this time, the following will be created: Virtual Machine (VM), internal boot disks, external disks, storage, network interface, public-ip, Network Security Group (NSG) - firewall, virtual network, SSH Key. Before cloud technology exists, this would take days or weeks!_

![](images/18.png)

After approximately 10-15 mins (it will depend on the region you are deploying) the ARM deployment (magic link) should complete, and then you will be able to see the data science environment deployed successfully as per example below.

Click in " **Go to Resource Group**" and you will be able to see the complete solution (whole infrastructure and the VM) for **cubeinbox** :

![](images/19.png)

![](images/20.png)

_Note:_ _After clicking this button, the Resource Group "cubeinbox" will be launched with all the solution deployed:_

![](images/21.png)

# Next Steps

Once you have provisioned your data science environment, check out the following
technical guides

- [Cost Management: Azure](./Cost-Management:-Azure): Learn how to get the best out of your credits
- [How to stop your data science environment](./How-to-stop-your-data-science-environment): How to stop your environment and save credits.
- [How to delete your data science environment](./Deleting-your-data-science-environment): How to remove your environment. You can always re-deploy it to get the latest release.
- [Schedule VM Auto-shutdown](./Implementing-VM-scheduled-auto-shutdown): How to save credits by setting up the VM Auto-shutdown
- [Dynamic IP Addresses](./Dynamic-IP-Addresses): Update your _Cube_ config if your IP changes
- [Code management and collaboration](./Code-Management-and-Collaboration): Tips on how to manage your code and work with others
- [Download the CSV (result file) from your data science environment](./Download-the-CSV-(result-file)-from-your-data-science-environment): Download from Jupyter
- [Upload Infrared Linescan into the data science environment](./Upload-Infrared-Linescan-into-the-data-science-environment): Upload to Jupyter

