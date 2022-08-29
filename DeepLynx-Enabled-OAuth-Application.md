## Creating a DeepLynx enabled OAuth application

You can create a DeepLynx enabled application under your personal DeepLynx account at any time. DeepLynx is a fully compliant OAuth2 identity provider. Developers can use Deep Lynx as an identity service for other applications.

An application is needed if you plan to have your outside integration/code/application communicate with DeepLynx on behalf of a user and your application interacts with the user it acts for. 

If your application cannot or does not have user interaction, e.g an application that simply sends data to DeepLynx periodically then see [Generating and Using API Keys](Generating-and-Using-API-Keys-Token)

## Create a Deep Lynx Enabled Application
1. Login to Deep Lynx (go to `{yourDeepLynxUrl}/oauth` in your browser) and navigate to the Profile page (it should be the page you see immediately after login)

Login Page

![image](uploads/0d17ff45427dc1c7faf09b7cc55c0c02/image.png)

Profile Page

![image](uploads/3cc4862114ab97a531ce938f9f004ea7/image.png)

2. In the bottom right-hand corner click on "Applications", you will be redirected to a page listing all current applications you've created for integration into Deep Lynx.

3. Click "Create New" and fill out the form on the subsequent page

4. On successful creation you will be redirected back to the Application list page - but you should see a banner at the top of the page. That banner includes the ID and Secret for your newly created application. WRITE THEM DOWN as this is the only time you'll see that application's secret. There is NO WAY to retrieve an application's secret after this page.
![image](uploads/f29cb6b20e4eec635f2bc08a4bfd1b7e/image.png).