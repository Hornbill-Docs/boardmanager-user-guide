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
