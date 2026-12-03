# Board View

Open a board to see its lanes and cards, move work between stages, and review card and board activity. For example, a team can use **To Do**, **In Progress**, and **Done** lanes to see where each piece of work stands.

## Before you begin

You need the **Boards User** role to access Board Manager. The permissions on each board determine which actions you can use, including moving or updating cards, managing shares, and changing the design. See [Boards Overview](/boardmanager-user-guide/overview) and [Board Manager roles](/boardmanager-config/setup/roles).

## Open or switch boards

1. Select **Boards** from the Hornbill left-hand menu.
2. In **Boards Overview**, select a board name or select **Open** on its tile.
3. To switch boards, select the **Boards** icon next to the controls in the board header and choose a board from the list.

![Example board with To Do, In Progress, and Done lanes, each containing one card. The To Do lane menu is outlined.](/_books/boardmanager-user-guide/images/board-view-lanes-and-cards.png)

The board header shows the name and any description. Each lane is a vertical area that holds cards. The number next to a lane name shows how many cards are in the lane. Use the ellipsis (**…**) in a lane header for actions on that lane. Use the ellipsis in the board toolbar for actions on the whole board and for display options.

## Find cards on the board

### Filter by text, type, or assignee

| Control | How to use it |
| --- | --- |
| **Filter** | Enter text such as part of a card title, then press **Enter** or select the magnifying glass. Select **X** in the field to clear the text filter. |
| **Card type buttons** | Select the icon for a card type displayed on the board, such as **Card** or **Incident**. The number on the button shows the count for that type. Select the button again to clear that type selection. |
| **Assignment bar** | Select the checkbox beside a member’s avatar to find cards assigned to that member. Clear the checkbox to remove that filter. |
| **Hide filtered cards** | Select the eye icon while a filter is active to hide cards that fall outside the filter. Toggle it again to show those cards alongside the matches. |

With a filter active, the lane counts reflect the matching cards. You can use the eye icon to keep the surrounding cards visible while you locate a match.

![Board toolbar with an active text filter, a clear button, the outlined eye icon, and the Card type filter.](/_books/boardmanager-user-guide/images/board-card-filter-controls.png)

### Change the board display

Open the board toolbar’s **…** menu and choose a display option.

| Option | What it does |
| --- | --- |
| **Fit to screen** | Fits the lanes within the available width. Select **Standard size** to return to the regular layout. |
| **Show Card Titles Only** | Collapses cards to their titles so you can scan more items. Select **Show Full Cards** to show the card content again. |
| **View Single Lane** | Shows one lane at a time. Use the arrows in the lane header to switch lanes. Select **Board View** from the board menu to return to the full board. |
| **Fullscreen** | Opens the board in full-screen mode. Press **Esc** to exit. |
| **Print View** | Opens a text layout grouped by lane. |

![Board toolbar menu with design, configuration, sharing, archive, timeline, print, selection, and display options.](/_books/boardmanager-user-guide/images/board-actions-menu.png)

## Work with cards

### Add a card to a lane

1. Open the **…** menu in the destination lane.
2. Select **Add Card**. The menu also shows any other supported add actions, such as **Add Note**, **Add Separator**, or **Add Task**. The board’s **Allowed Types** and installed applications determine which options appear.
3. Enter a **Title**. You can also enter **Content**, supply a **Link**, and choose a **Tag** when tags are available.
4. Select **Save**. The new card appears in the lane where you opened the menu.

For information about the fields and actions available on different kinds of cards, see [Card Types](/boardmanager-user-guide/card-types).

![Add Card dialog with the Title, Content, Link, and Tag fields and the Save button outlined.](/_books/boardmanager-user-guide/images/board-add-card-dialog.png)

### Open, edit, and review a card

Select a card to open its details. The header shows its title and current lane. When available, use **Edit** to change the card’s editable information. For a card linked to another Hornbill application, use the external-link icon on the card to open the source record.

| Card tab | What you can do |
| --- | --- |
| **Timeline** | Read posts and activity related to the card and use **Write a comment…** to add to the conversation. |
| **History** | Review when the card entered lanes. The history uses lane columns to show the card’s progress across the board. |

![Card details header with the current lane and the Timeline and History tabs outlined.](/_books/boardmanager-user-guide/images/board-card-timeline-and-history-tabs.png)

Depending on the card and your permissions, **More Actions** can include **Open Card in new Tab**, **Copy To Board**, and **Archive**. To copy a card, choose the destination board and lane when prompted.

![Card More Actions menu with Open Card in new Tab, Copy To Board, and Archive.](/_books/boardmanager-user-guide/images/board-card-more-actions.png)

### Move or assign a card

- **Move a card.** Drag the card to the target lane and drop it where you want it to appear. If you moved it by mistake, select **Undo Move** on the toolbar or press **Ctrl+Z** while Undo Move is available. You need the board’s **Move** permission, and the board must allow manual moves.
- **Assign a card.** Drag a member’s avatar from the assignment bar onto the card. You can associate more than one member with a card. You need permission to update cards and assign users.

### Apply an action to several cards

1. Open the board toolbar’s **…** menu and choose **Select Cards (Shift Click)**, or use **Shift+click** on a card to start selecting.
2. Select the cards you want to work with. To select the contents of one lane, use **Select All** from its lane menu.
3. Select the numbered **Selected card actions** button on the toolbar.
4. Choose **Move to Lane**, **Archive**, **Tag**, or **Copy to Board**, then complete the prompts for that action.
5. Choose **Clear Selection** to clear the selected cards. If selection mode is still enabled, choose **Stop Selecting Cards** from the board menu to return to opening cards with a click.

![Selected card actions button outlined beside its menu for moving, archiving, tagging, copying, or clearing two selected cards.](/_books/boardmanager-user-guide/images/board-selected-card-actions.png)

## Manage lanes

### Use the lane actions menu

Open the **…** menu beside the lane name. The actions depend on the lane contents, the board’s allowed card types, and your permissions.

| Lane action | What it does |
| --- | --- |
| **Add Card**, **Add Separator**, **Add Note**, or another add option | Adds the chosen type to this lane. |
| **Select All** | Selects cards in the lane for a bulk action. |
| **Move All to Lane**, **Archive All**, **Tag All**, or **Copy All To Board** | Applies the chosen action to cards in this lane. Confirm the destination or action when prompted. |
| **Collapse Lane** | Reduces the space used by the lane. Expand it from the collapsed lane when you need to see its cards again. |
| **Config Lane** | Opens the lane’s name, width, and behavior settings. |
| **Sort Lane** | Sorts the lane’s cards by **Title**, **Date entered lane**, or **Date Created**. Choose ascending or descending order, then select **Sort**. |
| **Automation** | Runs an autotask when a card enters or exits the lane. |

![Lane menu with the ellipsis outlined and options for adding cards, bulk actions, collapsing, configuration, sorting, and automation.](/_books/boardmanager-user-guide/images/board-lane-actions-menu.png)

### Add or arrange lanes in design mode

1. Open the board toolbar’s **…** menu and select **Design Board**.
2. Select **Add Lane**, enter the lane name and settings, then select **Add**.
3. Drag a lane header to change its position. Select a lane’s cog to change that lane’s settings.
4. Select **Finish Designing** to return to the regular board view.

![Board design mode with Add Lane and Finish Designing outlined and a configuration cog on each lane.](/_books/boardmanager-user-guide/images/board-design-mode.png)

### Configure lane behavior

Open **Config Lane** from a lane menu or select the lane’s cog in design mode. Update the settings and select **Save**.

| Setting | What it controls |
| --- | --- |
| **Name** | Text shown in the lane header. |
| **Width** and **Add Sub-headings for each column** | The lane’s width in columns and whether it displays subheadings for those columns. |
| **Set Lane Limit** | The card limit for the lane. |
| **Show time/date the card entered this lane** | Shows when each card arrived in the lane. |
| **Remove card after its been in this lane for...** | Removes cards from the board after they have spent the configured time in the lane. |
| **Make this lane a Rubbish bin to remove cards from board** | Uses the lane as a destination for removing cards from the board. |

![Config Lane dialog with fields for name and width and options for subheadings, limits, entry timestamps, and automatic removal.](/_books/boardmanager-user-guide/images/board-config-lane-dialog.png)

## Review activity, restore cards, and print

### Follow board activity

Open the board toolbar’s **…** menu and select **Timeline**. The board timeline shows activity such as cards being added, moved, or archived. Use **Sort By** to change the order, open a linked card from an entry, or comment on an entry when available. Select the follow control in the timeline header to follow the board.

### Archive and restore a card

1. Open a card and select **More Actions** → **Archive**.
2. Select **Confirm** in the **Remove Card** dialog. The card is removed from its lane and is available in the board’s archive.
3. To restore it, open the board toolbar’s **…** menu and select **See archived cards**.
4. Filter by card title or use **Archived From** and **Archived To** to narrow the list. Use **Last Lane** to check where the card was before it was archived.
5. In the **Restore** column, select **Choose lane** and select the lane to restore the card to. Select **View Board** to return to the board.

![Archived Cards view with title and date filters and the Choose lane restoration menu open.](/_books/boardmanager-user-guide/images/board-archived-card-restore.png)

### Print a board by lane

1. Open the board toolbar’s **…** menu and select **Print View**.
2. Use **Separators**, **Notes**, and **Card Content** to choose what appears in the text layout.
3. Select the printer icon to open the browser’s print dialog. Use **Board View** to return to the interactive board.

![Print View with the printer button outlined, display controls above, and cards listed under To Do, In Progress, and Done.](/_books/boardmanager-user-guide/images/board-print-view.png)

## Configure the board

The following actions are in the board toolbar’s **…** menu unless indicated otherwise. Availability depends on your permissions. For application-wide settings and workflow integrations, see the [Board Manager Configuration guide](/boardmanager-config/index).

### Edit board settings and theme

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

### Share the board and set permissions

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

### Define tags for the board

1. Select **Tags** and then **Add Tag**.
2. Enter a tag name, use the palette to choose a color, and select **+** to add the tag.
3. Apply the tag when creating or editing a card, or use **Tag** from **Selected card actions** to tag multiple cards.

![Tags dialog with a Tag name field, color picker, and outlined plus button.](/_books/boardmanager-user-guide/images/board-add-tag-form.png)

### Set up board and lane automation

1. Select **Automation** from the board menu for a board-wide rule, or from a lane menu for a lane-specific rule.
2. Enter an **Automation Name** and choose when the automation runs.
   - **Board triggers** are **Card Added**, **Card Removed**, and **Card Updated**.
   - **Lane triggers** are **Enters lane** and **Exits lane**.
3. Select an **Autotask**, complete any configuration it requests, and select **Save**.

For example, select **Enters lane** on a **Done** lane to run an autotask each time a card reaches that stage. The choices available in **Autotask** depend on your configuration. See [Board Manager Autotasks](/boardmanager-config/customize/auto-tasks).

![Board automation dialog with Automation Name, the Card Added trigger, and the Autotask selector.](/_books/boardmanager-user-guide/images/board-automation-setup.png)

### Create a template from the board

1. Select **Create Template**.
2. Enter a **Template Name** and a description.
3. Choose whether the template should include **shares**, **tags**, or **automations**.
4. Select **Create**. Use **Templates** in Boards Overview, or the template selector when creating a board, to reuse the template.

![Create Template dialog with options to include shares, tags, and automations.](/_books/boardmanager-user-guide/images/board-create-template-dialog.png)

### Configure shortcuts in the board header

If available, select the cog labeled **Configure Custom Buttons** in the board header. In **Manage Custom Buttons**, select **+** to add a button or use **Add Button Group** to organize several shortcuts.

Enter the button label and choose an icon and color. Select **Open URL**, **Popup**, or **Autotask** under **Action**, then fill in the fields for that action. Use **Show Button If...** to add a visibility rule, or **Add message to timeline** to record a message when the button runs. Select **Save**.

![Manage Custom Buttons form with label, icon, visibility rule, action, and timeline message options.](/_books/boardmanager-user-guide/images/board-custom-button-setup.png)
