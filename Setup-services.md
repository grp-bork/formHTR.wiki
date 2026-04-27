## Amazon

1. Search for and go to **IAM**  
2. On the left, click **Users**  
3. At the top right, click **Create user**  
4. Assign a meaningful name to the user, then click **Next**  
5. In **Permissions options**, select **Add user to group**  
6. Below, click **Create group** (top right button)  
7. In **Permissions policies**, search for “textract” and add **AmazonTextractFullAccess**  
8. Click **Create user group**  
9. In the **User groups** list, check the newly created group  
10. Click **Next**, then **Create user**  
11. In the list of created users, click your user  
12. In the **Security credentials** tab, find the **Access keys** section and click **Create access key**  
13. Select **Command Line Interface**  
14. Click **Create access key**

## Azure

1. Search for and click **Computer Vision**  
2. Click **Create** (top left)  
3. Fill in subscription, resource group (you can create one for this purpose), and the other fields on this screen  
4. Click **Review + create**  
5. After successful deployment, on the left click **Resource Management**, then **Keys and Endpoint**