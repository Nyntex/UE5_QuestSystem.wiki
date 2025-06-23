# Source: [Header](https://github.com/Nyntex/UE5_QuestSystem/blob/main/Plugins/QuestSystem/Source/QuestSystem/Public/QuestEnums.h)

Inherits: uint8 <br>
UENUM Specifier: BlueprintType

The status a quest or quest objective can have.

``` c++
enum class EQuestStatus : uint8
{
	INVALID,
	LOCKED,
	UNLOCKED,
	ACCEPTED,
	STARTING,
	IN_PROGRESS,
	COMPLETED,
	FAILED,
};
```