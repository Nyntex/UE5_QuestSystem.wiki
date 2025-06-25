# Source: [Header](https://github.com/Nyntex/UE5_QuestSystem/blob/main/Plugins/QuestSystem/Source/QuestSystem/Public/QuestSubsystem.h) | [Cpp](https://github.com/Nyntex/UE5_QuestSystem/blob/main/Plugins/QuestSystem/Source/QuestSystem/Private/QuestSubsystem.cpp) 

Inherits: -<br>
USTRUCT specifier: -<br>

This struct finds no use in blueprints and is only used for the quests TMap containing a AController* Key and a TArray<FQuestComparator> value, but TMaps do not accept TArray<> values so this struct wraps this array for use in TMaps.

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
    <td>TArray< FQuestComparator ></td>
    <td>QuestObjects</td>
    <td>Array containing FQuestComparators</td>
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
    <td>Clear</td>
    <td>-</td>
    <td>Empties and destroys all quests.</td>
  </tr>
  <tr>
    <td>TArray< FQuestComparator >&</td>
    <td>GetRef</td>
    <td>-</td>
    <td>Gets a reference to the array of this struct.</td>
  </tr>
  <tr>
    <td>TArray< FQuestComparator ></td>
    <td>Get</td>
    <td>-</td>
    <td>Gets a copy of the array of this struct.</td>
  </tr>
  <tr>
    <td>FQuestComparator </td>
    <td>operator[]</td>
    <td>int index</td>
    <td>Gets a copy of the QuestComparator at the given index of the array.</td>
  </tr>
</table>