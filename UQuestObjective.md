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
    <td><h5>FOnObjectiveStatusUpdated</h5></td>
    <td><h5>UQuestObjective* Modifier, <br>EQuestStatus UpdatedStatus, <br>EQuestStatus OldStatus</h5></td>
    <td><h5>Gets broadcasted when the status of the objective changes. <br>It broadcasts it's new status, it's old status and <br>a reference to itself in case something should happen <br>when specifically this objective changes.</h5></td>
  </tr>
  <tr>
    <td><h5>FOnProgressUpdated</h5></td>
    <td><h5>UObject* ProgressAdded</h5></td>
    <td><h5>Gets broadcasted when progress has been added to the objective. <br>Depending on the objective, like a time limit, this may get called quite often <br>so you should ensure that you really want to bind to this one.</h5></td>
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
    <td><h5>Public</h5></td>
    <td><h5>TMap< AController*, FTArrayQuestComparator ></h5></td>
    <td><h5>Quests</h5></td>
    <td><h5>The container for quests per controller allowing for future introduction of multiplayer.</h5></td>
  </tr>
</table>

## Public Functions

## Private Functions