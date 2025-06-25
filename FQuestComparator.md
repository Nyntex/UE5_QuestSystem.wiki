# Source: [Header](https://github.com/Nyntex/UE5_QuestSystem/blob/d00734ddd351b3b842e2df00842afafb8332e1f9/Plugins/QuestSystem/Source/QuestSystem/Public/QuestSubsystem.h#L15)

Inherits: -<br>
USTRUCT specifier: -<br>

This struct is used to compare classes and find quests based of their class.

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
    <td>UQuestObject*</td>
    <td>QuestObject</td>
    <td>-</td>
  </tr>
  <tr>
    <td>Public</td>
    <td>TSubclassOf< UQuestObject ></td>
    <td>QuestClass</td>
    <td>-</td>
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
    <td>bool</td>
    <td>operator==</td>
    <td>const FQuestComparator& other</td>
    <td>Checks if the class is the same, that the quest objects are the same and that their status is the same.</td>
  </tr>
  <tr>
    <td>bool</td>
    <td>operator!=</td>
    <td>const FQuestComparator& other</td>
    <td>not operator==</td>
  </tr>
</table>