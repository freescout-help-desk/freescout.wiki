## Instruction

In order to use G Suite email with FreeScout you need to create an App Password for the G Suite user.

According to G Suite support App Passwords will work forever - this authentication method will not be deprecated in the future. App Passwords do not belong to "Less Secure Apps" and are not related to them.

### 1. Allow G Suite users to turn on 2-step verification

As admin go to G Suite "**Security » Basic Settings**"(https://admin.google.com/example.org/AdminHome?hl=en#SecuritySettings:flyout=basic) and tick the `Allow users to turn on 2-step verification` checkbox:

![2020-05-21_10-01-33](https://user-images.githubusercontent.com/40499291/82522810-3f4b3500-9b4a-11ea-9a91-5c499402ada2.png)

### 2. Turn on 2-Step verification for a G Suite user

Follow [this instruction](https://support.google.com/accounts/answer/185839). You can use same phone number for different G Suite users.

![2020-05-21_10-12-58](https://user-images.githubusercontent.com/40499291/82523366-c1882900-9b4b-11ea-8b92-1862405286de.png)

### 3. Create an App Password for a G Suite user

Follow [this instruction](https://support.google.com/accounts/answer/185833?hl=en).

Go to your account's Security, click "2-Step Verification" and there at the bottom you'll see App Passwords section.

![2024-09-25_16-31-50](https://github.com/user-attachments/assets/e37d7a4a-86db-4a5b-b22d-98e33f87eb8e)


Now you can use this App Password as a `Password` in FreeScout's `Sending` and `Fetching` settings.


## Troubleshooting

#### If your FreeScout can't connect via IMAP anymore: imap_open(): Couldn't open stream {imap.gmail.com:993/imap/novalidate-cert/ssl}

Sometimes Google can ban your server's IP address - see [this issue](https://github.com/freescout-help-desk/freescout/issues/3272#issuecomment-1680285260). In this case contact Google support.