# Source: [Header](https://github.com/Nyntex/UE5_QuestSystem/blob/0e3cb7281b13d7505822cab57d9c5afe5a408744/Plugins/QuestSystem/Source/QuestSystem/Public/QuestProgressionObject.h#L14) | [Cpp](https://github.com/Nyntex/UE5_QuestSystem/blob/main/Plugins/QuestSystem/Source/QuestSystem/Private/QuestProgressionObject.cpp)

Inherits: UObject<br>
UCLASS specifier: Category="QuestSystem|Quest|Objective|Progressor",Abstract, Blueprintable, BlueprintType, meta=(EditInlineNew=true), DefaultToInstanced<br>

Every quest objective will have it's own quest progression object that gets used to add progress. You may be able to use the same progression object for multiple types of objectives, however the "ObjectiveToProgress" must be replaced in order for the correct objective to receive progress.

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
    <td>TSubclassOf< UQuestObjective></td>
    <td>ObjectiveToProgress</td>
    <td>-</td>
    <td>EditAnywhere, <br>BlueprintReadWrite, <br>Category = "QuestObjective", <br>meta=(ExposeOnSpawn=true)</td>
    <td>The class of the quest objective that should be progressed. This will do nothing if the quest objective that gets progressed using this progressor does nothing with the information contained in this object. This is usually done by casting, at least that's the easiest method I'd say.</td>
  </tr>
</table> 