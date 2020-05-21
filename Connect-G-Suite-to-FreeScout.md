In order to use G Suite email with FreeScout you need to create an App Password for the G Suite user.

## 1. Allow G Suite users to turn on 2-step verification

As admin go to G Suite [Security --> Basic Settings](https://admin.google.com/bsds.org/AdminHome?hl=en#SecuritySettings:flyout=basic) and tick the `Allow users to turn on 2-step verification` checkbox:

![2020-05-21_10-01-33](https://user-images.githubusercontent.com/40499291/82522810-3f4b3500-9b4a-11ea-9a91-5c499402ada2.png)

## 2. Connect phone number to user's account

Log in as the Microsoft Office 365 user at [https://outlook.office365.com/mail/](https://outlook.office365.com/mail/). You will be asked to provide a phone number to which SMS with the code will be sent. Same phone number can be used for different Microsoft Office 365 users.

## 3. Create App Password in Microsoft Office 365

As an Exchange user go to [https://aka.ms/CreateAppPassword](https://account.activedirectory.windowsazure.com/AppPasswords.aspx) and add an App Password. You can enter any name for the password.

Now you can use this App Password as a `Password` in FreeScout's `Sending` and `Fetching` settings. It may take about 20-30 minutes for the App Password to start working.
