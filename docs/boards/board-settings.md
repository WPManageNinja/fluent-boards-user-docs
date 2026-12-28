---
description: "Configure your FluentBoards Board Menu: board details, activity, notifications, labels, members, archived items, webhooks, export, and archiving."
---

# Board Settings

FluentBoards has a **Menu** option for your Boards. This **Menu** option allows you to make some changes to your Board as you want. In this guideline, we will show you how you can set these settings.

First, go to the FluentBoards **Dashboard** and select the **Boards** from the navbar. Now you have to open your specific **Board** to access the **Board Menu**.

## Board Menu

In the top right corner of your Board you will see a **Three Dot** button click on it to get the **Board Menu**.

![bords menu 1](../public/images/boards/board-settings/board-menu-1.webp)

A popup will come up with some options for your Board. We have discussed the options individually below.

![menu board fluentboards](../public/images/boards/board-settings/board-menu-2.webp)

> [!Note]
> The board menu is now fully customizable. If you are a developer, you can add, remove, or reorder items in the board menu by using a filter hook. For detailed instructions and code examples, please refer to our developer documentation:
>
>
>
> [Board Menu Customization Guide](https://developers.fluentboards.com/hooks/filters/#fluent_boards_board_menu_items){:target="_blank"}

### About this Board

Here, you can view details about the board, such as its Name, Description, Creator, and Creation date. Click the **Pencil** icon to edit the **Name** or **Description**.

Under **Board Details**, you'll see quick counts for Tasks, Stages, Labels, and Members.

If your board is a Roadmap-type board, you'll also see a **Roadmap Shortcode** and a **View Roadmap Report** link. Down at the bottom, you'll also see which **Folder** the board belongs to.

> [!Note]
> Learn more about Roadmap-type boards in our [Roadmap Overview](/fluentboards-roadmap-overview) guide.

![borad about 3](../public/images/boards/board-settings/about-this-borad-3.webp)


### Board Activity

In the **Board Activity** tab, you'll see a running log of key changes made to the board, such as adding a member, promoting someone to Manager, or changing the background. Each entry shows who made the change and how long ago.

![board activity 4](../public/images/boards/board-settings/board-activity-4.webp)

### Change Background

The **Change Background** option allows you to change the background of the Board.

- Under **Image**, click one of the five ready-made pictures to use it. These pictures are available in FluentBoards Pro.
- To use your own picture, click the **Image** icon next to them and upload it.
- Choose from the ready-made **Gradients** or **Color** swatches, or click the **Plus** icon next to either row to add a custom option.

The **Preview** section shows how your chosen background looks in **Light** and **Dark** mode. Click **Reset To Default** if you'd like to go back to the original background.

![board background image set](../public/images/boards/board-settings/change-background-5.webp)

![board background images](../public/images/boards/board-settings/change-background-26.webp)

### Notification Settings

From **Notification Settings**, you can control which notifications you get for this specific board. A **Notifications** panel will open.

The **Same as global settings** toggle makes this board follow your account-wide preferences. Turn it off to choose different settings for this board.

- **Task Watching:** Choose when you start watching a task automatically, using **Watch created tasks**, **Watch on commenting**, and **Watch on assigning**.
- **Notification Preferences:** Tick the events you want to hear about, such as **Comment**, **Mentions**, **Assigned to a task**, or **Stage Changed**.

Once you're done, click the **Save** button.

> [!Note]
> For your account-wide email notification preferences, see the [Notification Settings](/notification-settings) guide.

![board notification](../public/images/boards/board-settings/board-notification-settings-6.webp)

#### Mute Notification

Use the **Quiet this board** section at the top of the panel. Click the **Pause** button and choose how long to pause, such as **Until tomorrow** or **Until I turn it back on**. Your other boards keep notifying you as usual. Learn more in the [Pause Notifications](/notification-settings#pause-notifications) guide.

![pause board notifications](../public/images/boards/board-settings/pause-board-notifications-7.webp)


### Board Labels

Click on **Board Labels**, and you will see all the existing labels listed here, each shown next to its color. Use the **Change or add labels** search field to quickly find one, or click the **Add Label** button to create a new one.

If you want to edit an existing label, click on the **Pencil** Icon button next to the label name. Also choose a **color** for your label from the default options or select a **custom color**. Once done, click on the **Save** button. If you want to remove a label, simply click on the **Delete** button.

![board fluentboards label](../public/images/boards/board-settings/board-label-7.webp)

### Custom Fields

In FluentBoards, you can use **Custom Fields** to add extra data fields to your tasks. This feature helps you capture specific information relevant to your workflow directly within a task card.

#### Creating a New Custom Field

First, navigate to the board you want to add a custom field to. Click on the **Menu** from the top right corner of the board and select the **Custom Fields** option.

1. You will now see the Custom Fields panel. Click on the **Create Custom Field** button to get started.

![custom field board task](../public/images/boards/board-settings/custom-field-8.webp)

2. A pop-up window will appear. Here you will need to fill in two options:

 * **Title:** This will be the display title for your custom field.

 * **Type:** Choose the data type from the dropdown field, such as Number, Text, or Date.

3. After filling in the required information, click the **Create** button.


![custom field board task](../public/images/boards/board-settings/create-custom-field-9.webp)

#### Managing Custom Fields

Once created, your custom fields will be visible in all tasks on that board. You can also reorder them to better suit your needs.

To change the sequence of your custom fields, simply go to the **Custom Fields** settings panel. From there, you can **drag and drop** the fields into your desired order. The new order will be saved automatically.

> [!Note]
> To see how these fields show up and get filled in on an individual task, check out the [Custom Fields](/custom-fields-for-task) guide.

### Board Members

#### Add New Member

You can manage your board's members from here. In the **Board Members** search field, search for an existing WordPress user by **Name** or **Email**, then select them and click the **Add Member** button.

Existing members are listed under **Members**, each with a role dropdown. Open it to choose **Promote to Manager**, **Demote from Manager**, **Make Member**, or **Make Viewer**. The options depend on the member's current role.

A **Viewer** can open the Board and read it, but can't make changes. **Make Viewer** is available in FluentBoards Pro. Anyone with WordPress Admin access to your site is listed under **Also Has Access**, since Admins can view every board automatically.

![board member](../public/images/boards/board-settings/board-member-10.webp)

![make viewer](../public/images/boards/board-settings/make-viewer-27.webp)

#### Invite Member

If the person you want to add isn't a WordPress user yet, type their email address in the same field to switch to invite mode. Choose their role from the dropdown, then click the **Invite** button to send them an invitation to join the Board.

Down here you will also be able to see the *Pending Invitations*.

> [!Note]
> For more on member roles and permissions, see the [Member Roles](/member-roles) guide.

![board member invitation](../public/images/boards/board-settings/board-member-invitation-11.webp)


### Archived Items

The **Archived Items** panel has two tabs: **Archived Tasks** and **Archived Stages**.

Under **Archived Tasks**, you'll see every task you've archived, along with who archived it and when. Check the box next to a task, or click **Select All**, and use the **Restore** or **Delete** icon to bring it back or remove it for good. 

Once you've checked one or more boxes, a counter shows how many are selected, and you can use the **Actions** dropdown to **Restore Selected** or **Delete Selected** tasks all at once.

If an action fails for some of the tasks, those tasks stay selected so you can retry.

![archived items ](../public/images/boards/board-settings/archived-items-12.webp)

Next to the **Search task** box, click the **Sort** icon to switch between **Newest** and **Oldest**. This sorts archived tasks by the date you archived them, so the most recently archived tasks can come first.

![archived tasks sort](../public/images/boards/board-settings/archived-sort-25.webp)

Switch to the **Archived Stages** tab to see any Stages you've removed from the board. Click the **Restore** icon next to a Stage to bring it back, or the **Delete** icon to remove it permanently.

![board archived satge](../public/images/boards/board-settings/board-archived-satge-13.webp)

### Webhooks

Click **Webhooks** to set up an **Outgoing Webhook** for this board. FluentBoards sends a POST request to your chosen URL whenever a specific event happens on the board, such as a task being created or moved.

> [!Note]
> For full setup steps and the list of supported events, see the [Outgoing Webhooks](/outgoing-webhooks) guide. If you'd rather create tasks from an external source instead, check out [Incoming Webhooks](/incoming-webhook).

![Webhook](../public/images/boards/board-settings/webhook-14.webp)


### Associated CRM Contacts

The **Associated CRM Contacts** option in your board menu displays the *CRM contacts* linked to your tasks and to the board itself.

Under **Board Contact**, you'll see the single contact linked to the board, along with their **Tags** and **Lists**. Clicking on the **Task Contacts** count will reveal the tasks associated with those CRM contacts.

> [!Note]
> Learn more about connecting CRM contacts to your boards and tasks in the [FluentCRM integration](/fluentboards-integration-with-fluentcrm) guide.

![associate contact crm contact](../public/images/boards/board-settings/associate-contact-crm-contact-15.webp)

### Duplicate Board

If you wish to duplicate the board, simply select the **Duplicate Board** option. Then, provide a title for your duplicate board and choose from the **Keep Tasks**, **Keep Labels**, **Keep Members**, **Keep Custom Fields**, and **Keep Templates** checkboxes which information you'd like to copy along with it. 

Once you're done, click the **Duplicate** button.

![board duplicate ](../public/images/boards/board-settings/duplicate-board-16.webp)

### Make a Template

If you wish to convert this board into a reusable template, select **Make Template**. Add an optional description in the **Template Descriptions** field, then choose a **Category**, such as **Project Management**, **Development**, or **Marketing**, from the dropdown. Once you're done, click the **Make Template** button.

![Make a Template](../public/images/boards/board-settings/make-template-17.webp)

### Share

The **Share** option puts every way to share your board in one place. You can embed the board for your members, show it to anyone on your website, and manage your task links.

> [!Note]
> The **Members** and **Public board** tabs are available in FluentBoards Pro. Anyone who can edit the board can use **Task links**.

Click the **Three Dot** button and select **Share**. A **Share** panel will open with three tabs.

![share menu](../public/images/boards/board-settings/share-menu-21.webp)

> [!Note]
> Your site admin can turn board and task sharing off for the whole site in **General Settings**. While a switch is off, its tab is hidden from the **Share** panel.

#### Members

Use the **Members** tab to embed the board on a page that only its members can open. Click the **Copy** icon next to **Shortcode** and paste it into any WordPress page. Admins and members of this board can see it. Everyone else can't.

![share members tab](../public/images/boards/board-settings/share-members-22.webp)

Learn how to add it to a page in the [Shortcodes](/shortcodes#members-only-board-shortcode) guide.

#### Public board

Use the **Public board** tab to show your board to anyone on your website, without asking them to log in. Visitors can only view the board. They can't edit anything.

Turn on the **Allow public access** toggle to switch on the public view. Then click the **Copy** icon next to **Public shortcode** and paste it into any WordPress page. Learn how in the [Shortcodes](/shortcodes#board-shortcode) guide.

Under **What visitors can see**, choose how your public board looks and what it shows:

- **Layouts**: Tick the views visitors can use: **Kanban**, **List**, or **Table**. Choose at least one.
- **Default**: Choose the view visitors see first.
- **Appearance**: Choose **Match site theme** to use your website's fonts, or **Fluent Boards style** to use the FluentBoards look.
- **Visible stages**: Show **All stages**, or pick only the stages you want visitors to see. Tick **Show completed tasks** to include finished tasks.
- **Task card fields**: Tick what each card shows: **Assignees**, **Labels**, **Dates**, **Priority**, and **Board Members**.
- **Task details**: Tick **Allow visitors to open tasks** to let visitors read a task's details. Once it's on, you can also show the **Description**, **Subtasks**, **Attachments**, and **Comments**.

Once you're done, click the **Save** button.

Visitors can also search the board to find tasks quickly. Attachments stay hidden unless you turn them on.

![share public board tab](../public/images/boards/board-settings/share-public-23.webp)

#### Task links

Use the **Task links** tab to see every task on this board that has a public link. Under **Public links**, you will find each task, who shared it, and when.

Click the **Manage link** button next to a task. A **Share Task** pop-up will appear. From here, you can:

- Change what visitors see on the shared page, then click the **Save** button.
- Click the **Reset link** button to give the task a brand-new link. The old link stops working.
- Click the **Disable link** button to stop sharing the task.

To create a new link, open the task and select **Share Task** from the **Three Dot** menu. Learn more in [Share a Task with a Read-Only Link](/task-action#share-a-task-with-a-read-only-link).

![share task links tab](../public/images/boards/board-settings/share-task-links-24.webp)

### Export

You can export your whole board as a **JSON** or **CSV** file in FluentBoards. The export will include all task details, but keep in mind that **assignee information won’t be included**.

To export, go to the board you want to export and click on the **board menu** button in the **top-right corner**.

A pop-up will appear with the **Export** option. Click on it, and you’ll see two formats: **JSON** and **CSV**. Select your preferred format, and your board will be exported.

![export feature 1](../public/images/boards/board-settings/export-feature-18.webp)

Here, the **JSON** is for exporting your board in JSON format, and the **CSV** button is exporting your Board in CSV format.

> [!Note]
> Once you have your exported file, see the [Import Your Boards](/import-boards-into-fluentboards#import-from-fluentboards) guide to learn how to bring a **JSON** export back into FluentBoards, or the [Import CSV File](/import-boards-into-fluentboards#import-csv-file) section for your **CSV** export.

![export feature 2](../public/images/boards/board-settings/export-feature-19.webp)

### Archive Board

If you no longer need a board in your active list, select **Archive Board**. A confirmation pop-up reminds you that archived boards can be restored at any time, but they won't appear in your active boards list until then. 

Click **Archive This Board** to confirm, or **Cancel** to back out.

![Archive the Board](../public/images/boards/board-settings/archive-the-board-20.webp)
