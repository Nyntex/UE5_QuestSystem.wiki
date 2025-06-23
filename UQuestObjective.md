# Source: [Header](https://github.com/Nyntex/UE5_QuestSystem/blob/main/Plugins/QuestSystem/Source/QuestSystem/Public/QuestObjective.h) | [Cpp](https://github.com/Nyntex/UE5_QuestSystem/blob/main/Plugins/QuestSystem/Source/QuestSystem/Private/QuestObjective.cpp)
Inherits: UGameInstanceSubsystem <br>
UCLASS Specifier: Category="QuestSystem|Quest|Objective", BlueprintType, Abstract, Blueprintable, EditInlineNew

The Quest Objective tells a quest object when it's done. A Quest Object can have multiple
Quest Objectives and only when every Objective is completed the quest is considered to be completed.

The following methods should get overwritten when creating a child:
- GetObjectiveDescription : The description that may get shown in the ui
- Initialize : (Call Parent) Initializes the data by getting all required pointers and makes the quest ready to be started.
- AddProgress : Adds progress towards the quest objective through the QuestProgressionObject
- UpdateStatus : (Call Parent) Used to update the objective's status. Add functionality to when a specific status is hit.
- TickObjective : If your objective requires tick you need to enable "ShouldTick" and then overwrite this event.
- TryStartObjective : Override if you want to have your own starting behavior

## Delegates

<table>
  <tr>
    <th width=25%>Identifier</th>
    <th width=25%>Parameters</th>
    <th width=50%>Description</th>
  </tr>
  <tr>
    <td>FOnObjectiveStatusUpdated</td>
    <td>UQuestObjective* Modifier, <br>EQuestStatus UpdatedStatus, <br>EQuestStatus OldStatus</td>
    <td>Gets broadcasted when the status of the objective changes. <br>It broadcasts it's new status, it's old status and <br>a reference to itself in case something should happen <br>when specifically this objective changes.</td>
  </tr>
  <tr>
    <td>FOnProgressUpdated</td>
    <td>UObject* ProgressAdded</td>
    <td>Gets broadcasted when progress has been added to the objective. <br>Depending on the objective, like a time limit, this may get called quite often <br>so you should ensure that you really want to bind to this one.</td>
  </tr>
</table>

## Member

<table>
  <tr>
    <th width=5%>Publicity</th>
    <th width=35%>Type</th>
    <th>Identifier</th>
    <th width=35%>Description</th>
  </tr>
  <tr>
    <td>Public</td>
    <td>TMap< AController*, FTArrayQuestComparator ></td>
    <td>Quests</td>
    <td>The container for quests per controller allowing for future introduction of multiplayer.</td>
  </tr>
</table>

## Public Functions

## Private Functions