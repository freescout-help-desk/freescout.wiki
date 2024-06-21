## Instruction

In order to use G Suite email with FreeScout you need to create an App Password for the G Suite user.

### 1. Allow G Suite users to turn on 2-step verification

As admin go to G Suite [Security --> Basic Settings](https://admin.google.com/bsds.org/AdminHome?hl=en#SecuritySettings:flyout=basic) and tick the `Allow users to turn on 2-step verification` checkbox:

![2020-05-21_10-01-33](https://user-images.githubusercontent.com/40499291/82522810-3f4b3500-9b4a-11ea-9a91-5c499402ada2.png)

### 2. Turn on 2-Step verification for a G Suite user

Follow [this instruction](https://support.google.com/accounts/answer/185839). You can use same phone number for different G Suite users.

![2020-05-21_10-12-58](https://user-images.githubusercontent.com/40499291/82523366-c1882900-9b4b-11ea-8b92-1862405286de.png)

### 3. Create an App Password for a G Suite user

Follow [this instruction](https://support.google.com/accounts/answer/185833?hl=en).

![2020-05-21_10-20-45](https://user-images.githubusercontent.com/40499291/82523736-c9949880-9b4c-11ea-9def-0aa7a9fe240f.png)


Now you can use this App Password as a `Password` in FreeScout's `Sending` and `Fetching` settings.

According to G Suite support App Passwords will work forever - this authentication method will not be deprecated in the future.


## Troubleshooting

#### If your FreeScout can't connect via IMAP anymore: imap_open(): Couldn't open stream {imap.gmail.com:993/imap/novalidate-cert/ssl}

Sometimes Google can ban your server's IP address - see [this issue](https://github.com/freescout-help-desk/freescout/issues/3272#issuecomment-1680285260). In this case contact Google support.