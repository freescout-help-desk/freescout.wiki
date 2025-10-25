> If you need to migrate from Help Scout you can use [Help Scout to FreeScout Migration Module](https://github.com/freescout-help-desk/freescout/wiki/Community-Modules).

You can migrate to FreeScout basically from any helpdesk using [Help Desk Migration Service](https://help-desk-migration.com/freescout/).

To migrate you will need to install the **latest version** of the [API & Webhooks Module](https://freescout.net/module/api-webhooks) (**make sure to install the latest version, otherwise migration may not work properly**).

Before migrating you don't have to remove existing tickets from FreeScout.

During migration it's impossible to preserve other system's ticket numbers.

If during migration Help Desk Migration Service will ask you to map conversation fields, map them this way:
* **Type**: Chat » Email
* **Status**: Open » Active

Also keep in mind that in case of `chat` conversations, after importing, support agent replies will not reach the customer linked to the `chat` conversation, as connection to customer's messenger can't be imported.
&nbsp;
&nbsp;
&nbsp;

![2021-03-04_10-17-40](https://user-images.githubusercontent.com/40499291/109925491-e44a8f00-7cd2-11eb-8d2b-43af2a0c5725.png)

## Migration Process

Ensure FreeScout is ready — install the [API & Webhooks Module](https://freescout.net/module/api-webhooks) in your FreeScout instance — it’s essential for migration.

If you want to bring your custom fields along, you’ll need the [Custom Fields Module](https://freescout.net/module/custom-fields/).
And if tags are part of your migration mission, grab the [Tags Module](https://freescout.net/module/tags/) to make sure they’re included, too.

### 1. Connect Your Platforms

* 	Sign up or log in to [Help Desk Migration Wizar](https://app.help-desk-migration.com/?utm_source=listing&utm_medium=freescout-wiki&utm_campaign=freescout)[d](https://app.help-desk-migration.com/?utm_source=listing&utm_medium=freescout-wiki&utm_campaign=freescout).
* 	Select your Source and enter the necessary credentials.
* 	Select FreeScout as your Target and provide the URL and API key.

![Help Desk Migration - Screenshot 1](https://github.com/user-attachments/assets/99eb529b-78d5-40bc-901a-85dca130c3f0)

### 2. Map Your Data

Match fields between your source help desk and FreeScout. 

![Help Desk Migration - Screenshot 2](https://github.com/user-attachments/assets/28ec34e4-377f-41c4-b423-33c381ba0c08)

To migrate agents, start by creating them manually. Then, if any of your agents are inactive or deleted, make sure to designate a default agent. This ensures that any tickets without a specific agent will be assigned to the default, keeping everything in order during the migration.

![Help Desk Migration - Screenshot 2-2](https://github.com/user-attachments/assets/7f882bfe-720e-4323-a6ba-38828ebd3a06)

Pay extra attention to:
* 	Custom fields (you need to create them manually in Freescout)
* 	Ticket priorities and statuses

![Help Desk Migration - Screenshot 3](https://github.com/user-attachments/assets/311b6a02-d4e5-4755-85a2-3a3276582e5f)

### 3. Run a Demo Migration 

Test the process by migrating a small data set — it's free. Review the results in FreeScout and adjust mappings as needed.

![Help Desk Migration - Screenshot 4](https://github.com/user-attachments/assets/d03dfb20-bc86-4f72-90a1-447454c49390)

Check the Demo results to verify that data appears in FreeScout as expected. You can adjust mapping and re-run your Demo as many times as needed (or if such an option is needed).

![Help Desk Migration - Screenshot 5](https://github.com/user-attachments/assets/976b6a84-9efa-4954-81cb-9a651a0150dd)

In the support service plans, you can get more features and extended support hours.

![Help Desk Migration - Screenshot 6](https://github.com/user-attachments/assets/dba523fc-a4d5-4acd-aec9-9c3cb4a3a78c)

### 4. Start Full Migration

Happy with the Demo results? Complete payment and launch your Full Migration.

Tip: _Large migrations take time. Avoid making changes in FreeScout during the process._

![Help Desk Migration - Screenshot 7](https://github.com/user-attachments/assets/7bfd8ef0-0866-4faa-a8a0-e934ed7a4fd2)

If you have questions or need assistance, Help Desk Migration’s support team will be ready to help.