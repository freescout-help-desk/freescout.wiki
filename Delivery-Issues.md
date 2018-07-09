Sometimes email service providers (especially Yahoo and Hotmail/Outlook/Live) may start to reject emails sent by your mailing server. Here is the list of common issues and solutions.

## Yahoo.com

**553 5.7.2 [TSS09] All messages from 123.45.67.890 will be permanently deferred; Retrying will NOT succeed. See https://help.yahoo.com/kb/postmaster/SLN3436.html**

Solution. Submit the following [form](https://io.help.yahoo.com/contact/index?y=PROD_POST&token=w5FCchB1dWHZDkMtMbkiWS%2FolUOf8at02BNo0Vv4K5ZVXo60zVrIKWKK47bbe4sOwkpvLfgNeQP%2FC%205zFtbBR09YD0536rfHLp%20Bjf%20GQIJpuCbt%20vRoU8qX8EKygEWITTl2J2TV04sXtxFpC7fMMwrpuNoxvWgo2EYloKkaFtqTLwKOUmR7kg%3D%3D&locale=en_US&page=contactform&selectedChannel=email-icon&isVip=false). If some of our emails were breaking their rules, after few days you they will send examples of those emails to your email.

## Outlook.com / Hotmail.com / Live.com

**550 5.7.1 Unfortunately, messages from [123.45.67.890] weren't sent. Please contact your Internet service provider since part of their network is on our block list (AS3140). You can also refer your provider to http://mail.live.com/mail/troubleshooting.aspx#errors. [SN1NAM04FT055.eop-NAM04.prod.protection.outlook.com]**

Submit the following [form](https://support.microsoft.com/en-us/getsupport?oaspworkflow=start_1.0.0.0&wfname=capsub&productkey=edfsmsbl3&locale=en-us&ccsid=635611717755428181). Most likely after few days they will allow to send emails from your IP.

## QQ.com

**550 Ip frequency limited [Blocked IP 123.45.67.890]. http://service.mail.qq.com/cgi-bin/help?subtype=1&&id=20022&&no=1000725**

Chinese QQ mail usually does not accept emails from servers located far away from China. Submitting this [form](http://mail.qq.com/cgi-bin/help_feedback_rcverr) usually does not help. Possible solution is to get a [server in Singapore](https://github.com/freescout-helpdesk/freescout/wiki/Choosing-a-Server) or use one of the [email service providers](https://github.com/freescout-helpdesk/freescout/wiki/Sending-Methods#user-content-email-service-providers) to send outgoing emails.