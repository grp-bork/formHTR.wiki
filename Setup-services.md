### Amazon

Search for and go to IAM
On the left, click **Users**
At the top right, click **Create user**
Assign a meaningful name to the user, then click **Next**
In **Permissions options**, select **Add user to group**
Below, click **Create group** (top right button)
In **Permissions policies**, search for “textract” and add **AmazonTextractFullAccess**
Click **Create user group**
In the **User groups** list, check the newly created group
Click **Next**, then **Create user**
In the list of created users, click your user
In the **Security credentials** tab, find the **Access keys** section and click **Create access key**
Select **Command Line Interface**
Click **Create access key**

### Azure

Search for and click **Computer Vision**
Click **Create** (top left)
Fill in subscription, resource group (you can create one for this purpose), and the other fields on this screen
Click **Review + create**
After successful deployment, on the left click **Resource Management**, then **Keys and Endpoint**
