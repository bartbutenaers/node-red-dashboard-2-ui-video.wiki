This tutorial explains how to apply custom styling to this video widget, to give it a look and feel of your preference.

To achieve this, custom ***CSS classes*** will be applied to this ui node.  That is the standard way of working like the core dashboard D2 widgets.

## Static class(es)
Apply fixed CSS class name(s):

1. First add a ui-template node to your flow, where you can specify all the required CSS classes:

   ![image](https://github.com/user-attachments/assets/98553934-d750-40e3-afcb-e3490bef921e)

   In this case we have create 2 CSS classes, one for a thick red border and one for a thick green border.  But of course you can specify whatever CSS styling, to achieve your favorite look and feel.

   Make sure the ui-template *'Type'* property is *'CSS (All Pages)'*.

2. Now apply that class name in the config scren of the ui-video node:

   ![image](https://github.com/user-attachments/assets/65bf0012-a3c2-4b58-bb96-a17e152fa3a2)

3. After deploying the flow, the red border becomes visible around the video widget:

   ![image](https://github.com/user-attachments/assets/63488426-c895-45da-aabb-11ce4940fbfe)

## Dynamic class(es)
It is possible to apply CSS class name(s) dynamically via input messages:

The following demo shows [this](https://github.com/bartbutenaers/node-red-dashboard-2-ui-video/blob/main/examples/dynamic%20css%20classes.json) example flow in action:

![video-dynamic-css](https://github.com/user-attachments/assets/800eaef6-2579-4dbb-bfde-1971b378589e)
