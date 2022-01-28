# Application Interface

The application interface is very simple and some clicks will do everything.

## 1. Game Selection

First screen asks you which game you want to manage (MoM or D2E).

![Game Selection](https://github.com/malkavk/ValkyrieScenariosManager/blob/main/resources/game_selection.png)

After that a *loading* screen appears, while the application downloads some information from Valkyrie site.

## 2. Quests Selection

Having the online data, the application will proceed to main screen. 

At this point you will see a toolbar at bottom, having buttons to show...

### New quests

![New Quests](https://github.com/malkavk/ValkyrieScenariosManager/blob/main/resources/new_scenarios.png)

### Quests with available updates

![Upgradable Quests](https://github.com/malkavk/ValkyrieScenariosManager/blob/main/resources/update_scenarios.png)

### Quests for removal
![Removable Quests](https://github.com/malkavk/ValkyrieScenariosManager/blob/main/resources/delete_scenarios.png)

Each of this screens have same layout:

- On top-left corner displays amount of marked quests for that operation and total available;
- On top-right corner there is an icon that indicates if none, some or all quests of that type are marked. Click this icon will select all or none quest;
- A list of quests. For each quest there are two elements:
    - Quest icon at left (that is download while application is in use)
    - A button with quest name on default quest language

To select a quest, just click on it.

Quests for removal are quests that you don't want anymore. After remove a quests it will appear again as available for download. 

## 2. Batch Operation

Last screen displays how many items are select for each type of operation and a button.

![Execute screen](https://github.com/malkavk/ValkyrieScenariosManager/blob/main/resources/execute.png)

Clicking this button, all interface elements stop working while downloads and removals are executed.

After all operations are done data about quests are reloaded.

The only rule about these operations is that when a quest is marked for update its removal is ignored.

**OBSERVATION:** Sometimes because some download error (for example) a quest may not be downloaded. In these cases all operations canceled and the application will reload every data and interface component.