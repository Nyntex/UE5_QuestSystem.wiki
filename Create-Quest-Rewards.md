Now rewards are also quite important in my opinion, players should be rewarded when completing a quest, don't you think?
There usually aren't too many different rewards types, some may give some cash, others give experience points and more others give you items, you should create a reward for each one of these types, so you don't need a quest reward class for every different item you may want to give out to a player.

There isn't really much to the quest rewards, they only have one important method, "ClaimRewards" whenever it get's called it should give out the rewards to the owner of the quest. The quest or quest objective that owns this reward should check whether it can be claimed or not.

### A. C++

Create a child class of UQuestReward and overwrite the singular available method that you need to change. 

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

<img src="https://github.com/user-attachments/assets/5447c074-d449-47c9-b366-50de3f637ad5" width=40%></img>
<img src="https://github.com/user-attachments/assets/c373a9cc-0d88-4c88-a6b0-dcf8be7706c1" width=40%></img>