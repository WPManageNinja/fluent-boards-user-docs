---
description: "Connect FluentBooking to FluentBoards and turn every booking into a task, with its own stage, labels, assignees, priority and due date."
---

# FluentBoards Integration with FluentBooking

Suppose a client books a meeting with you, and your team needs to prepare for it. With FluentBooking, that booking can automatically become a task on your FluentBoards Board. Here we will show you how to set up this integration in a few simple steps.

This integration works with the free versions of both plugins. Before you start, install and activate FluentBoards and [FluentBooking](https://wordpress.org/plugins/fluent-booking/). You also need a booking event and a Board where you can add tasks.

## Integration with Booking Event

Go to the FluentBooking **Dashboard** and select **Calendars** from the top menu. Then click on the name of the booking event where you want to integrate FluentBoards.

![open booking event 1](../public/images/integrations/fluentboards-integration-with-fluentbooking/open-booking-event-1.webp)

Select **Integrations** from the left sidebar. Click the **Add New Integration** button, then select **FluentBoards Integration** from the dropdown to open the *FluentBoards Integration Feed*.

![add new integration 2](../public/images/integrations/fluentboards-integration-with-fluentbooking/add-new-integration-2.webp)

## Configure FluentBoards Integration Feed

Now here you need to configure your **FluentBoards Integration Feed** to add a Task from your FluentBooking to FluentBoards. Fields marked with a red star are required.

**A. Feed Name:** Keep the default name, or type one that helps you recognize this feed.

**B. Fluent Boards Configuration:** From the dropdowns here, select the Board and Stage for the task. You can also select Labels, Assignees, and Priority. The **Assignees** list shows the Members of your selected Board.

**C. Task Title:** Type the Task Title. Click the **Three Dot** icon to add booking details with shortcodes (placeholders that fill in automatically). For example, <span v-pre>`Discovery Call with {{guest.full_name}}`</span> adds the name of the person who booked.

**D. Description:** Write the Task Description using the Visual or Code editor. You can type shortcodes here too. For example, <span v-pre>`{{guest.note}}`</span> adds the note from the booking.

**E. Submitter Name:** Add the <span v-pre>`{{guest.full_name}}`</span> shortcode to get the Submitter Name, or type a custom value.

**F. Submitter Email:** Add the <span v-pre>`{{guest.email}}`</span> shortcode. If you use FluentCRM and a contact with this email already exists, it is linked with the task.

**G. Due Type:** Choose **Booking Date** to count from the moment the task is created. Choose **Meeting Date** to count from the day of the meeting.

**H. Due Date:** Use the **Plus (+)** or **Minus (-)** icons to set the number of days. With **Meeting Date**, **-1** makes the task due one day before the meeting. With **Booking Date**, **0** or a minus number makes the task due right away. A due date that falls in the past also becomes due right away.

**I. Start Date:** By default, the task starts when it is created. Check **Do not set a start date on the task** to leave the start date empty.

**J. Task Position:** Choose whether the task is added to the **Top** or **Bottom** of the Stage.

**K. Event Trigger:** Check when to create the task: **Booking Confirmed**, **Booking Completed**, or **Booking Cancelled**. Each option you check creates its own task.

**L. Status:** Check **Enable This feed** if you want to create a Task with this booking event.

Click on the **Save Feed** button to save this FluentBoards Integration Feed.

![configure integration feed 3](../public/images/integrations/fluentboards-integration-with-fluentbooking/configure-integration-feed-3.webp)

Back on the **Integrations** page, your new **FluentBoards Integration Feed** appears in the list. Use the toggle to enable or disable it anytime, or click the **Pencil** icon to edit it and the **Trash** icon to delete it.

![manage integration feed 4](../public/images/integrations/fluentboards-integration-with-fluentbooking/manage-integration-feed-4.webp)

Now, your task will be automatically generated when a booking matches your **Event Trigger**. It will be placed into the Board and Stage you've chosen.

![task on board 5](../public/images/integrations/fluentboards-integration-with-fluentbooking/task-on-board-5.webp)

Simply click on the task to see the booking details.

![task details 6](../public/images/integrations/fluentboards-integration-with-fluentbooking/task-details-6.webp)
