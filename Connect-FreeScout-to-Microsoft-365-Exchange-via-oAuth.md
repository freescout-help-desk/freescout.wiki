1) Register an app in "Azure Active Directory » App registrations » New Registration". Set **Web** as Redirect URI and enter https://yourdomain.com/mailbox/oauth. You can read more on creating apps [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app)

2) In the app settings in "API permissions" click "Add a permission", then "Microsoft Graph" and choose Delegated permissions: IMAP.AccessAsUser.All, offline_access, SMTP.Send

![2022-03-09_16-54-36](https://user-images.githubusercontent.com/40499291/157455524-ef5641dc-9024-4214-96d0-01b5aab14fbb.png)

3) In "Authentication » Supported account types" select **Accounts in any organizational directory (Any Azure AD directory - Multitenant)**.

4) Open app's Overview and copy "Application (client) ID" to FreeScout into Username field in "Fetching Emails" for the mailbox.

![2022-03-09_16-57-26](https://user-images.githubusercontent.com/40499291/157456097-80b11ae7-3c30-4ddc-89f7-8eb2ea7eec1e.png)

4. Create secret in "Certificates & secrets". Set expiration date as far as possible (usually 2 years).