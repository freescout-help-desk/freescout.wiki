1. Register an app in "Azure Active Directory » App registrations » New Registration". Set "Web" for Redirect URI and enter https://yourdomain.com/mailbox/oauth. You can read more on creating apps [here](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app)
2. In the app settings in "API permissions" click "Add a permission", then "Microsoft Graph" and choose Delegated permissions: IMAP.AccessAsUser.All, offline_access, SMTP.Send
3. In Authentication >> Supported account types select "Accounts in any organizational directory (Any Azure AD directory - Multitenant)"
3. Open app's Overview and copy "Application (client) ID" and copy it.
4. Create secret in "Certificates & secrets". Set expiration date as far as possible (usually 2 years).