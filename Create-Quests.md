You usually won't need to create children of UQuestObjects in c++, but if you want to add more behavior, for example when progress is added, you can overwrite it. 
Usually you would create children in blueprints and change the quest using the quest rewards and quest objectives.
What you can do, when overwriting the quest, is add behavior for other systems, like game modifiers that change when a specific quest is running, for example a damage amplifier for enemies or changes to the weather which do not relate to quest objectives.

# (optional) Create your own quest class

### A. C++

The examples will use Rider IDE, so if you use Visual Studio the steps might be a little bit different. <br>
1. To create a new quest you will need to create a new class that inherits from UQuestObject.

<img src="https://github.com/user-attachments/assets/a060de1b-af08-48ea-841e-2b565c855f15" width=40%></img>
<img src="https://github.com/user-attachments/assets/6a53bb6d-919a-4a49-8b83-e12a3dc9e0aa" width=40%></img>

``` c++
#pragma once

#include "CoreMinimal.h"
#include "QuestObject.h"
#include "MyQuest.generated.h"

UCLASS()
class YOURGAME_API UMyQuest : public UQuestObject
{
	GENERATED_BODY()
};
```

2. From here you can overwrite the methods:
``` c++
public:
	virtual bool Unlock_Implementation() override;

	virtual bool Initialize_Implementation() override;

	virtual void OnModifierStatusUpdated_Implementation(UQuestObjective* UpdatedModifier, EQuestStatus NewStatus, EQuestStatus OldStatus) override;

	virtual void ProgressQuest_Implementation(UQuestProgressionObject* Progress) override;

	virtual void QuestFinished_Implementation(EQuestStatus Status) override;

	virtual void QuestStarted_Implementation() override;

	virtual void QuestTick_Implementation(float DeltaTime) override;

	virtual bool AcceptQuest_Implementation() override;

	virtual bool StartQuest_Implementation() override;
``` 
---
### B. Blueprint

1. You can create an object of type QuestObject:

![image](https://github.com/user-attachments/assets/82549570-f93d-457a-8df9-60beb278be24)

2. Overwrite the functions you want to change:

![image](https://github.com/user-attachments/assets/0cc9d8e1-fd8c-41a7-a804-121a41f120aa)

# 1. Create Objectives

Now that you have the quest we can create objectives to make the quest finishable.

### A. C++

1. Create a child of UQuestObjective:

<img src="https://github.com/user-attachments/assets/4ed09fc5-12b7-4ad8-bb08-360d0ed220ba" width=40%></img>
<img src="https://github.com/user-attachments/assets/0a34c535-1f7d-4c98-b419-df3a0d3c2dff" width=40%></img>

2. Overwrite methods

You can overwrite all blueprint native events and you should set in the constructor whether the objective needs to tick or not. Remember, the objective's tick function won't run if you don't set "ShouldTick" to true.

``` c++
#pragma once

#include "CoreMinimal.h"
#include "QuestObjective.h"
#include "MyQuestObjective.generated.h"

UCLASS()
class YOURGAME_API UMyQuestObjective : public UQuestObjective
{
	GENERATED_BODY()

public:
	UMyQuestObjective();
	
	virtual void Initialize_Implementation(UQuestObject* OwningQuest) override;

	virtual void AddProgress_Implementation(UQuestProgressionObject* Progress, bool& Consume) override;

	virtual void ForceStatus_Implementation(EQuestStatus NewStatus) override;

	virtual void StartObjective_Implementation(UQuestObject* Quest) override;

	virtual void TickObjective_Implementation(UQuestObject* Quest, float DeltaTime) override;

	virtual void UpdateStatus_Implementation(EQuestStatus NewStatus) override;
};
```

# 2. Create Rewards

Now rewards are also quite important in my opinion, players should be rewarded when completing a quest, don't you think?
There usually aren't too many different rewards types, some may give some cash, others give experience points and more others give you items, you should create a reward for each one of these types, so you don't need a quest reward class for every different item you may want to give out to a player.

### A. C++

Just like in the other steps, create a child class of UQuestReward and overwrite the singular available method that you need to change. 

1. Create a child quest reward

<img src="https://github.com/user-attachments/assets/b77aa55a-ec89-4f51-bd4b-99dbe6f326d4" width=40%></img>
<img src="https://github.com/user-attachments/assets/5c6174a1-78dd-4ec8-8a5f-c3f8e0c6e677" width=40%></img>

2. Overwrite ClaimReward

``` c++
#pragma once

#include "CoreMinimal.h"
#include "QuestReward.h"
#include "MyQuestReward.generated.h"

UCLASS()
class YOURGAME_API UMyQuestReward : public UQuestReward
{
	GENERATED_BODY()

public:
	virtual void ClaimReward_Implementation() override;
};
```

### B. Blueprint

![image](https://github.com/user-attachments/assets/5447c074-d449-47c9-b366-50de3f637ad5)
![image](https://github.com/user-attachments/assets/c373a9cc-0d88-4c88-a6b0-dcf8be7706c1)
