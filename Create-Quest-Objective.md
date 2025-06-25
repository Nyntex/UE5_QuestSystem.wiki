You can either create a child of UQuestObjective in c++ or blueprint, the decision is yours. Just make sure that, when overriding, that you check whether or not the function needs a call to it's parent function because it might not work otherwise, "Initialize" and "UpdateStatus" need one for example.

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

	virtual bool TryStartObjective_Implementation(UQuestObject* Quest) override;

	virtual void StartObjective_Implementation(UQuestObject* Quest) override;

	virtual void TickObjective_Implementation(UQuestObject* Quest, float DeltaTime) override;

	virtual void UpdateStatus_Implementation(EQuestStatus NewStatus) override;
};
```
---
### B. Blueprint

1. Create the blueprint child <br>
<img src="https://github.com/user-attachments/assets/4fa8c3ad-b043-4c89-83bb-69e2d617ce4b" width=40%></img>


2. Overwrite available methods <br>
<img src="https://github.com/user-attachments/assets/60b84553-c5c3-4bf0-8175-b2febcc0c123" width=40%></img>
