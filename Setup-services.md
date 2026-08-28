These instructions describe how to set up the individual services required for this tool to function. They are kept as up to date as possible; however, no direct links are included, and no responsibility is assumed for any discrepancies, as these services change frequently and evolve over time.

All three services provide free tier for their usage with a limited capacity. Details on the pricing of the individual services are linked below. While the free tier is available, payment details might be required by the services anyway.

## Google Cloud (Vision API)

1. Go to **Google Cloud Console**  
2. At the top, select or create a project  
3. In the top search bar, search for **Vision API** and open it  
4. Click **Enable**  

### Create Service Account

5. In the left menu, go to **IAM & Admin** → **Service Accounts**  
6. Click **Create Service Account**  
7. Enter a meaningful name, then click **Create and continue**  
8. In **Grant this service account access**, add the role:  
   - **Cloud Vision API User** (or **Editor** if broader access is needed)  
9. Click **Continue**, then **Done**

### Create Access Key

10. In the list of service accounts, click the one you just created  
11. Go to the **Keys** tab  
12. Click **Add Key** → **Create new key**  
13. Select **JSON**  
14. Click **Create** (the key file will be downloaded)
15. Store the downloaded JSON key securely  

```
{
  "type": "service_account",
  "project_id": "theid",,
  "private_key_id": "thekey",
  "private_key": "-----BEGIN PRIVATE KEY-----anotherkey-----END PRIVATE KEY-----\n"
  "client_email": "emailaddress",
  "client_id": "id",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "someurl",
  "universe_domain": "googleapis.com"
}
```

([pricing](https://cloud.google.com/vision/pricing))

## Amazon Textract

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

__Amazon__

```
{
    "ACCESS_KEY": "YOUR_KEY_ID_HERE",
    "SECRET_KEY": "YOUR_ACCESS_KEY_HERE",
    "REGION": "YOUR_REGION_NAME_HERE"
}
```

([pricing](https://aws.amazon.com/textract/pricing/]))

## Azure AI Document Intelligence

1. Search for and click **Computer Vision**  
2. Click **Create** (top left)  
3. Fill in subscription, resource group (you can create one for this purpose), and the other fields on this screen  
4. Click **Review + create**  
5. After successful deployment, on the left click **Resource Management**, then **Keys and Endpoint**

```
{
    "SUBSCRIPTION_KEY": "YOURKEYHERE",
    "ENDPOINT": "https://ENDPOINT"
}
```

([pricing](https://azure.microsoft.com/en-us/pricing/details/document-intelligence/))