In order to use G Suite email with FreeScout you need to create an App Password for the G Suite user.

## 1. Allow G Suite users to turn on 2-step verification

As admin go to G Suite [Security --> Basic Settings](https://admin.google.com/bsds.org/AdminHome?hl=en#SecuritySettings:flyout=basic) and tick the `Allow users to turn on 2-step verification` checkbox:

![2020-05-21_10-01-33](https://user-images.githubusercontent.com/40499291/82522810-3f4b3500-9b4a-11ea-9a91-5c499402ada2.png)

## 2. Turn on 2-Step verification for a G Suite user

Follow [this instruction](https://support.google.com/accounts/answer/185839).

## 3. Create App Password in Microsoft Office 365

As an Exchange user go to [https://aka.ms/CreateAppPassword](https://account.activedirectory.windowsazure.com/AppPasswords.aspx) and add an App Password. You can enter any name for the password.

Now you can use this App Password as a `Password` in FreeScout's `Sending` and `Fetching` settings. It may take about 20-30 minutes for the App Password to start working.
