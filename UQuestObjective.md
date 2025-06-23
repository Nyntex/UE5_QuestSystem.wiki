# Source: [Header](https://github.com/Nyntex/UE5_QuestSystem/blob/main/Plugins/QuestSystem/Source/QuestSystem/Public/QuestObjective.h) | [Cpp](https://github.com/Nyntex/UE5_QuestSystem/blob/main/Plugins/QuestSystem/Source/QuestSystem/Private/QuestObjective.cpp)
Inherits: UGameInstanceSubsystem <br>
UCLASS Specifier: Category="QuestSystem|Quest|Objective", BlueprintType, Abstract, Blueprintable, EditInlineNew

The Quest Objective tells a quest object when it's done. A Quest Object can have multiple
Quest Objectives and only when every Objective is completed, except for optional objectives, they can also fail, 
the quest is considered to be completed.

## Inherit
The following methods should get overwritten when inheriting from this class:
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
    <td>FOnObjectiveStatusUpdated</td>
    <td>OnObjectiveStatusUpdatedDelegate</td>
    <td>The delegate that gets broadcasted when the objective's status changes.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>FOnProgressUpdated</td>
    <td>OnProgressUpdatedDelegate</td>
    <td>The delegate that gets broadcasted whenever the objective receives progress.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>EQuestStatus</td>
    <td>Status</td>
    <td>The current status of this objective. Used by the quest Object that owns this objective to decide whether the quest is completed or not.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>TArray< UQuestReward* ></td>
    <td>ObjectiveRewards</td>
    <td>The rewards this objective grants when it is completed and the rewards are getting collected. The reward may do additional stuff on claim.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>bool</td>
    <td>FailingObjectiveFailsQuest</td>
    <td>This is probably always true, but useful if you have optional objectives that are not required to be completed for a quest to finish. A quest that owns only optional quests that all fail will still count as completed when the last objective fails.</td>
  </tr>
  <tr>
    <td>Private</td>
    <td>bool</td>
    <td>ShouldTick</td>
    <td>Whether the quest should tick this objective.</td>
  </tr>
</table>

## Methods

<table>
  <tr>
    <th width=15%>Type</th>
    <th width=15%>Identifier</th>
    <th width=25%>Parameter</th>
    <th width=45%>Description</th>
  </tr>
  <tr>
    <td>void</td>
    <td>AddProgress</td>
    <td>UQuestProgressionObject* Progress</td>
    <td>Adds progression through the given progression object. Should always call "BroadcastProgress" when overwritten.</td>
  </tr>
  <tr>
    <td>void</td>
    <td>BroadcastProgress</td>
    <td>UObject* AddedProgress</td>
    <td>Broadcasts OnProgressUpdatedDelegate.</td>
  </tr>
  <tr>
    <td>FString <br>const</td>
    <td>GetObjectiveDescription</td>
    <td>-</td>
    <td>Does nothing by itself. Overwrite it to add your custom description based on the progress of this objective.</td>
  </tr>
  <tr>
    <td>void</td>
    <td>Initialize</td>
    <td>UQuestObject* Quest</td>
    <td>Initializes default variables, grabs references and makes the objective ready to start. The status will be set to "STARTING". Call the parent function when overwriting.</td>
  </tr>
  <tr>
    <td>bool</td>
    <td>TryStartObjective</td>
    <td>UQuestObject* Quest</td>
    <td>Tries to start the quest and returns whether it was successful or not. This method checks whether it can start and then calls "StartObjective"</td>
  </tr>
  <tr>
    <td>void</td>
    <td>StartObjective</td>
    <td>UQuestObject* Quest</td>
    <td>Starts the objective.</td>
  </tr>
  <tr>
    <td>void</td>
    <td>TickObjective</td>
    <td>UQuestObject* Quest, <br>float DeltaTime</td>
    <td>The tick function for the objective. Does not get called if the objective should not get ticked.</td>
  </tr>
  <tr>
    <td>void</td>
    <td>UpdateStatus</td>
    <td>EQuestStatus NewStatus</td>
    <td>Checks whether the objective status should change and if it should it will also broadcast the corresponding delegate. This gets usually called when progress is added. Should get overwritten when inheriting and when you do, ensure that you call the parent only when the update should succeed.</td>
  </tr>
  <tr>
    <td>bool <br>const</td>
    <td>NeedsTick</td>
    <td>-</td>
    <td>Just returns the result of "ShouldTick" but makes it not editable for classes outside of this one. Used by the owning quest to decide if it needs to tick.</td>
  </tr>
  <tr>
    <td>void</td>
    <td>ClaimRewards</td>
    <td>-</td>
    <td>Claims the rewards when the objective is completed. Does usually only get called when the quest tries to claim the rewards but is not limited to.</td>
  </tr>
  <tr>
    <td>void</td>
    <td>ForceStatus</td>
    <td>EQuestStatus NewStatus</td>
    <td>Forces a new status onto this objective. This does no checking, it just forces it. Used mainly to forcefully fail or succeed, use with caution!</td>
  </tr>
  <tr>
    <td>AController* <br>const</td>
    <td>GetController</td>
    <td>-</td>
    <td>Gets the controller owning the quest that is owning this objective.</td>
  </tr>
  <tr>
    <td>UQuestObject* <br>const</td>
    <td>GetOwningQuestObject</td>
    <td>-</td>
    <td>Gets the quest object that owns this objective.</td>
  </tr>
</table>
