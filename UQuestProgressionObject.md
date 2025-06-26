# Source: [Header](https://github.com/Nyntex/UE5_QuestSystem/blob/0e3cb7281b13d7505822cab57d9c5afe5a408744/Plugins/QuestSystem/Source/QuestSystem/Public/QuestProgressionObject.h#L14) | [Cpp](https://github.com/Nyntex/UE5_QuestSystem/blob/main/Plugins/QuestSystem/Source/QuestSystem/Private/QuestProgressionObject.cpp)

Inherits: UObject<br>
UCLASS specifier: Category="QuestSystem|Quest|Objective|Progressor",Abstract, Blueprintable, BlueprintType, meta=(EditInlineNew=true), DefaultToInstanced<br>

Every quest objective may have it's own quest progression object or share one with a few others that match the data, that gets used to add progress. You may be able to use the same progression object for multiple types of objectives, however the "ObjectiveToProgress" must be replaced in order for the correct objective to receive progress.

### But what is it used for?
Depending on the use case it might not be a smart way to let quests handle their progression themselves, for example an objective where you need to eliminate a certain number of very specific enemies. These enemies may spawn in over time so instead of letting the quest search for these enemies the whole time and bind to kill events these enemies may just send a progress command to the quest system which then handles the progression of all quests that rely on this exact (or not exact) enemy to be killed.
This does mean that you don't have to use this if you think that's too much of a hassle, you can let the objectives completely update themselves and connect them with your other systems which suits you more.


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