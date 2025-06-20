# Source: [Header](https://github.com/Nyntex/UE5_QuestSystem/blob/main/Plugins/QuestSystem/Source/QuestSystem/Public/QuestSubsystem.h) | [Cpp](https://github.com/Nyntex/UE5_QuestSystem/blob/main/Plugins/QuestSystem/Source/QuestSystem/Private/QuestSubsystem.cpp) 

Inherits: UGameInstanceSubsystem <br>
UCLASS Specifier: -

This is the subsystem you can access from anywhere. Here you can unlock, accept, start quests. Simply get the subsystem and call any of the public functions. <br>For example, to unlock a new quest you can simply do one of these things:

<img src="https://github.com/user-attachments/assets/cd640d8a-98e2-4f07-a1d5-bf6e4e9ed1d5" style="width:auto;"></img>

or, given you have a quest object already:

<img src="https://github.com/user-attachments/assets/a53f23e5-a9a2-418d-918f-e80ca518da3c" width="30%" height="150px"></img>
<img src="https://github.com/user-attachments/assets/b1eaab6e-4f50-4f8b-ad90-56246d0ee639" width="30%" height="150px"></img>





## Members

 <table style="width=50%">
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
    <td>TMap< <br>AController*, <br>FTArrayQuestComparator ></td>
    <td>Quests</td>
    <td>TMap< <br>AController*, <br> FTArrayQuestComparator >()</td>
    <td>-</td>
    <td>The container for quests per controller allowing for future introduction of multiplayer.</td>
  </tr>
  <tr>
    <td>Private</td>
    <td>FQuestComparator </td>
    <td>InvalidQuestComparator</td>
    <td>FQuestComparator()</td>
    <td>-</td>
    <td>A standard initialized QuestComparator that can be used as a reference to check if an invalid object has been given out.</td>
  </tr>
</table> 

## Public Methods

<table>
  <tr>
    <th>Type</th>
    <th>Identifier</th>
    <th>Parameter</th>
    <th>UFUNCTION</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>virtual void <br>override</td>
    <td>Initialize</td>
    <td>FSubsystemCollectionBase&</td>
    <td>-</td>
    <td>Initializes and resets the quests container.</td>
  </tr>
  <tr>
    <td>virtual void <br>override</td>
    <td>Deinitialize</td>
    <td>-</td>
    <td>-</td>
    <td>Clears quest container and stops the subsystem.</td>
  </tr>
  <tr>
    <td>UQuestObject* <br>const</td>
    <td>GetQuestObject</td>
    <td>TSubclassOf< UQuestObject>, <br>AController*</td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Gets the corresponding quest object based of the given class for that controller or returns null if it doesn't exist.</td>
  </tr>
  <tr>
    <td>TArray< UQuestObject*> <br>const</td>
    <td>GetQuestObjects</td>
    <td>AController*</td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Returns the array containing all quests that have been created for that controller.</td>
  </tr>
  <tr>
    <td>AController* <br>const</td>
    <td>GetQuestOwner</td>
    <td>TSubclassOf< UQuestObject></td>
    <td> BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Returns the first controller that has the specified quest class as an existing quest. Existing means it has been created through any means, so the quest could still be locked and not available to that controller.</td>
  </tr>
  <tr>
    <td>UQuestObject*</td>
    <td>UnlockQuest</td>
    <td>TSubclassOf< UQuestObject>, <br>AController*</td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Unlocks the given quest. If the quest does not exist it gets created for the corresponding controller and this quest also gets unlocked directly.</td>
  </tr>
  <tr>
    <td>UQuestObject*</td>
    <td>UnlockQuestObject</td>
    <td>UQuestObject*</td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Tries to unlock the given quest. This checks whether this quest has a valid quest comparator and if it does not a new one will be created.
It shouldn't happen that you have a quest object without also having the corresponding comparator, so if this happens something went severly wrong.</td>
  </tr>
  <tr>
    <td>bool <br>const</td>
    <td>IsQuestUnlocked</td>
    <td>TSubclassOf< UQuestObject>, <br>AController*</td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Checks whether a quest exists and is not in the locked or invalid state.</td>
  </tr>
  <tr>
    <td>UQuestObject*</td>
    <td>AcceptQuest</td>
    <td>TSubclassOf< UQuestObject>, <br>AController*</td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Tries to accept the given quest. If the quest does not exist it gets created for the corresponding controller, since this is a new comparator it must first be unlocked.</td>
  </tr>
  <tr>
    <td>UQuestObject*</td>
    <td>AcceptQuestObject</td>
    <td>UQuestObject*</td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Tries to accept the given quest. This checks whether this quest has a valid quest comparator and if it does not a new one will be created.</td>
  </tr>
  <tr>
    <td>UQuestObject*</td>
    <td>InitalizeQuest</td>
    <td>TSubclassOf< UQuestObject>, <br>AController*</td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Tries to initialize the given quest and makes it ready to be started. If the quest does not exist it gets created for the corresponding controller, since this is a new comparator it must first be unlocked.</td>
  </tr>
  <tr>
    <td>UQuestObject*</td>
    <td>InitializeQuestObject</td>
    <td>UQuestObject*</td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Tries to initialize the given quest. This checks whether this quest has a valid quest comparator and if it does not a new one will be created.</td>
  </tr>
  <tr>
    <td>UQuestObject*</td>
    <td>StartQuest</td>
    <td>TSubclassOf< UQuestObject>, <br>AController*</td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Tries to start the given quest. If the quest does not exist it gets created for the corresponding controller, since this is a new comparator it must first be unlocked.</td>
  </tr>
  <tr>
    <td>UQuestObject*</td>
    <td>StartQuestObject</td>
    <td>UQuestObject*</td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Tries to accept the given quest. This checks whether this quest has a valid quest comparator and if it does not a new one will be created.</td>
  </tr>
  <tr>
    <td>void</td>
    <td>AddProgress</td>
    <td>AController*, <br>UQuestProgressionObject*, <br>TSubclassOf< UQuestObject></td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Tries to add progress to the given quest class for the given controller. This progress can be anything specified in the object itself.</td>
  </tr>
  <tr>
    <td>UQuestObject*</td>
    <td>ApplyCommandToQuest</td>
    <td>TSubclassOf<UQuestObject>, <br>AController*, <br>EQuestEnterCommand</td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Uses the command to let a quest enter a specific state, like unlocked, starting or in progress. If the quest does not exist it gets created for the corresponding controller, since this is a new comparator it will only be unlocked if used with the unlocked command.</td>
  </tr>
  <tr>
    <td>bool</td>
    <td>EnsureControllerEntryExists</td>
    <td>AController*</td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Checks if the entry for the given controller exists and if not creates it, then returns whether the controller entry is valid.</td>
  </tr>
  <tr>
    <td>void</td>
    <td>ClearQuests</td>
    <td>-</td>
    <td>BlueprintCallable, <br>Category = "QuestSystem"</td>
    <td>Clears the quest container</td>
  </tr>
</table>

## Private Methods


<table>
  <tr>
    <th>Type</th>
    <th>Identifier</th>
    <th>Parameter</th>
    <th>UFUNCTION</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>FQuestComparator&</td>
    <td>GetQuestComparatorForController</td>
    <td>TSubclassOf< UQuestObject>, <br>const AController*</td>
    <td>-</td>
    <td>Tries to receive the quest comparator containing the quest object for the specified controller.</td>
  </tr>
  <tr>
    <td>FQuestComparator</td>
    <td>CreateNewComparator</td>
    <td>TSubclassOf< UQuestObject>, <br>AController*, <br>bool</td>
    <td>-</td>
    <td>Creates a new comparator to add to the quests container.</td>
  </tr>
  <tr>
    <td>bool</td>
    <td>AddQuestComparator</td>
    <td>FQuestComparator&, <br>AController*</td>
    <td>-</td>
    <td>Adds the given comparator to the controllers available quests.</td>
  </tr>
</table>