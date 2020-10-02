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
