# Configure the board

The following actions are in the board toolbar’s **…** menu unless indicated otherwise. Availability depends on your permissions. For application-wide settings and workflow integrations, see the [Board Manager Configuration guide](/boardmanager-config/index).

## Edit board settings and theme

Select **Config Board** to open **Edit Board**. Update the name or description, expand the relevant section, and select **Save**.

| Section or action | What it controls |
| --- | --- |
| **Allowed Types** | The types of card that can be added to the board. |
| **Scrum Options** | The **Enable Story Points** setting. |
| **Advanced Config** | Whether to disable syncing card data from other applications or disable manual moves so cards move via workflow. |
| **Custom Fields** | Additional fields used to display board-specific information on cards. |
| **Archive** | Archives the entire board. Archived boards are listed under **Archived Boards** in Boards Overview. |

To change the board’s appearance, choose **Set Theme** from the board menu and select an available theme.

![Edit Board dialog with the Scrum Options, Advanced Config, and Custom Fields sections expanded.](/_books/boardmanager-user-guide/images/board-edit-settings.png)

## Share the board and set permissions

1. Select **Share Board**.
2. Under **Share With**, choose **User**, **Role**, or **Group**, then find and select the recipient.
3. Select the permissions the recipient needs and select **Share**. Use the permissions table in **Board Shares** to review existing access.

| Permission | What it allows |
| --- | --- |
| **View** | Opens and views the board. |
| **Move** | Moves cards. Users with this permission appear in the assignment bar. |
| **Update** | Updates cards and assigns users. |
| **Add** | Adds and removes cards. |
| **Manage** | Shares the board and changes permissions. |
| **Design** | Designs the board. |

![Share With form showing the recipient type and the View, Move, Update, Add, Manage, and Design permission checkboxes.](/_books/boardmanager-user-guide/images/board-share-permissions-form.png)

## Define tags for the board

1. Select **Tags** and then **Add Tag**.
2. Enter a tag name, use the palette to choose a color, and select **+** to add the tag.
3. Apply the tag when creating or editing a card, or use **Tag** from **Selected card actions** to tag multiple cards.

![Tags dialog with a Tag name field, color picker, and outlined plus button.](/_books/boardmanager-user-guide/images/board-add-tag-form.png)

## Set up board and lane automation

1. Select **Automation** from the board menu for a board-wide rule, or from a lane menu for a lane-specific rule.
2. Enter an **Automation Name** and choose when the automation runs.
   - **Board triggers** are **Card Added**, **Card Removed**, and **Card Updated**.
   - **Lane triggers** are **Enters lane** and **Exits lane**.
3. Select an **Autotask**, complete any configuration it requests, and select **Save**.

For example, select **Enters lane** on a **Done** lane to run an autotask each time a card reaches that stage. The choices available in **Autotask** depend on your configuration. See [Board Manager Autotasks](/boardmanager-config/customize/auto-tasks).

![Board automation dialog with Automation Name, the Card Added trigger, and the Autotask selector.](/_books/boardmanager-user-guide/images/board-automation-setup.png)

## Create a template from the board

1. Select **Create Template**.
2. Enter a **Template Name** and a description.
3. Choose whether the template should include **shares**, **tags**, or **automations**.
4. Select **Create**. Use **Templates** in Boards Overview, or the template selector when creating a board, to reuse the template.

![Create Template dialog with options to include shares, tags, and automations.](/_books/boardmanager-user-guide/images/board-create-template-dialog.png)

## Configure shortcuts in the board header

If available, select the cog labeled **Configure Custom Buttons** in the board header. In **Manage Custom Buttons**, select **+** to add a button or use **Add Button Group** to organize several shortcuts.

Enter the button label and choose an icon and color. Select **Open URL**, **Popup**, or **Autotask** under **Action**, then fill in the fields for that action. Use **Show Button If...** to add a visibility rule, or **Add message to timeline** to record a message when the button runs. Select **Save**.

![Manage Custom Buttons form with label, icon, visibility rule, action, and timeline message options.](/_books/boardmanager-user-guide/images/board-custom-button-setup.png)
