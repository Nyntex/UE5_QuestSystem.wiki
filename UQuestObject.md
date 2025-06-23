# Source: [Header](https://github.com/Nyntex/UE5_QuestSystem/blob/main/Plugins/QuestSystem/Source/QuestSystem/Public/QuestObject.h) | [Cpp](https://github.com/Nyntex/UE5_QuestSystem/blob/main/Plugins/QuestSystem/Source/QuestSystem/Private/QuestObject.cpp) 

Inherits: UObject, FTickableGameObject <br>
UCLASS Specifier: Category="QuestSystem|Quest", BlueprintType, Blueprintable, Abstract

The abstract quest class to derive from when creating new quests

## Delegates
<table>
  <tr>
    <th width=20%>Identifier</th>
    <th width=50%>Parameters</th>
    <th width=30%>Description</th>
  </tr>
  <tr>
    <td>FOnQuestStarted</td>
    <td>UQuestObject* Quest</td>
    <td>Gets broadcasted when the quest starts.</td>
  </tr>
  <tr>
    <td>FOnQuestTick</td>
    <td>UQuestObject* Quest, <br>float DeltaTime</td>
    <td>Gets broadcasted when the quest ticks.</td>
  </tr>
  <tr>
    <td>FOnQuestFinished</td>
    <td>UQuestObject* Quest, <br>EQuestStatus QuestFinishedStatus</td>
    <td>Gets broadcasted when the quest finishes, be it completed or failed.</td>
  </tr>
  <tr>
    <td>FOnQuestProgressUpdated</td>
    <td>UQuestObject* Quest, <br>TArray< UQuestObjective* >& QuestObjectives, <br>UQuestProgressionObject* Progress</td>
    <td>Gets broadcasted when an objective receives progress.</td>
  </tr>
</table>

## Members
<table>
  <tr>
    <th width=5%>Publicity</th>
    <th width=35%>Type</th>
    <th>Identifier</th>
    <th width=35%>Description</th>
  </tr>
  <tr>
    <td>Public</td>
    <td>FName</td>
    <td>QuestName</td>
    <td>The name of the quest.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>AController*</td>
    <td>QuestOwningController</td>
    <td>The controller owning this quest.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>FOnQuestStarted</td>
    <td>OnQuestStartedDelegate</td>
    <td>Gets broadcasted when the quest starts.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>FOnQuestTick</td>
    <td>OnQuestTickDelegate</td>
    <td>Gets broadcasted when the quest ticks.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>FOnQuestFinished</td>
    <td>OnQuestFinishedDelegate</td>
    <td>Gets broadcasted when the quest finishes, either by failing or completing.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>FOnQuestProgressUpdated</td>
    <td>OnQuestProgressUpdatedDelegate</td>
    <td>Gets broadcasted when the quest updates its state.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>TArray< UQuestObjective* ></td>
    <td>QuestObjectives</td>
    <td>The objectives of the quest. The quest usually defines if it's completed or failed through these objectives.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>TArray< UQuestReward* ></td>
    <td>QuestRewards</td>
    <td>The rewards for the quest itself, not to confuse with the rewards for the objectives.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>bool</td>
    <td>ShouldTick</td>
    <td>Toggles if the quest should tick.</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>EQuestStatus</td>
    <td>QuestStatus</td>
    <td>The status of the quest, like locked or in progress.</td>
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
    <td>-</td>
    <td>-</td>
    <td>-</td>
    <td>-</td>
  </tr>
</table>