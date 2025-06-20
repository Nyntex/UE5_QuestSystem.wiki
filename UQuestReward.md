# Source: [Header](https://github.com/Nyntex/UE5_QuestSystem/blob/0e3cb7281b13d7505822cab57d9c5afe5a408744/Plugins/QuestSystem/Source/QuestSystem/Public/QuestReward.h#L15C23-L15C36) | [Cpp](https://github.com/Nyntex/UE5_QuestSystem/blob/main/Plugins/QuestSystem/Source/QuestSystem/Private/QuestReward.cpp)

Inherits: UObject <br>
UCLASS specifier: Category="QuestSystem|Quest|Rewards", Blueprintable, BlueprintType, Abstract, DefaultToInstanced, EditInlineNew

Every quest and quest objective can have an unlimited amount of these so it's better to create more small rewards that can be added to different quests and objectives instead of creating one large reward that might only work for one specific quest. Examples are gold, experience and item rewards.

## Member

 <table>
  <tr>
    <th>Publicity</th>
    <th>Type</th>
    <th>Identifier</th>
    <th>Initializer</th>
    <th>UPROPERTY</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>Public</td>
    <td>UQuestObject*</td>
    <td>OwningQuest </td>
    <td>nullptr</td>
    <td>BlueprintReadOnly, <br>VisibleInstanceOnly, <br>Category="QuestReward", <br>meta=(ExposeOnSpawn=true)</td>
    <td>The quest that owns this reward.</td>
  </tr>
</table> 

## Methods

<table>
  <tr>
    <th>Type</th>
    <th>Identifier</th>
    <th>Parameter</th>
    <th>UFUNCTION</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>void</td>
    <td>ClaimReward</td>
    <td>-</td>
    <td>BlueprintCallable, BlueprintNativeEvent, Category="QuestReward"</td>
    <td>Claims the rewards. <br>Overwrite this to add your own behavior for receiving the specified reward.</td>
  </tr>
  <tr>
    <td>UQuestSubsystem* <br>const</td>
    <td>GetQuestSubsystem</td>
    <td>-</td>
    <td>BlueprintCallable, <br>Category="QuestReward", <br>BlueprintPure</td>
    <td>Getter for the quest subsystem, since we inherit UObject and that has no world context and no access to standard getters of GameInstanceSubsystems</td>
  </tr>
</table> 

