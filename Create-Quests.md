Before we start make sure you have read the 3 parts that lead up to this:

- (Optional) [Create Quest Class](https://github.com/Nyntex/UE5_QuestSystem/wiki/Create-Quests-Class)
- [Create Quest Objective](https://github.com/Nyntex/UE5_QuestSystem/wiki/Create-Quest-Objective)
- [Create Quest Rewards](https://github.com/Nyntex/UE5_QuestSystem/wiki/Create-Quest-Rewards)

Now we do the blueprint part of the "Create Quest Class"-guide, use for this the quest base class you created or the default quest object class from this plugin.

1. Create quest object

<img src="https://github.com/user-attachments/assets/ae447bb7-be90-4034-a192-ce497a065b0a" width=40%></img>

2. Add Objectives

For us the graph is not interesting, we only need the details panel which should look somewhat like this:
<img src="https://github.com/user-attachments/assets/65251839-47b3-4704-9e29-e565301b65c1" width=40%></img>

Here you can already guess what we are going to add. Press the + icon for quest objectives and choose your quest objective for this quest. You can have an unlimited amount of these per quest, but you usually won't have more than like 4 per quest. <br>
With our objective selected we can expand the details panel a bit and see all the exposed variables of our objective. That's where you'd change things like the time limit, amount of monsters the player needs to kill and things like that. In my case I created an objective that is just a time limit, and if this objective fails the whole quest fails:

<img src="https://github.com/user-attachments/assets/aaafd033-2ef8-4b39-9d59-a0330934f36f" width=40%></img>

What I could do here is set "Failing Objective Fails Quest" to false and give a reward, so if the player completes the quest in that time he'd instead receive additional rewards instead of failing the quest when the time runs out.

3. Add Rewards

As stated in one sentence before, I could add rewards to the objective and already change it's behavior.<br>
To add a reward to the objective you simply click the + icon in the objective rewards line of the objective and choose your reward or in the quest itself, in my case, I want to unlock a new quest when this one is completed: 

<img src="https://github.com/user-attachments/assets/7f072126-e6ac-4249-ac72-776466cf9e32" width=40%></img>

Now we can expand the reward and change what is rewarded, I could unlock any quest from here, that's where you'd change the items or the amount of xp and gold the player would receive for completing this objective or quest.

---

The quest is complete now and we can create the next one, we can reuse all the rewards and objectives and change them for each quest individually without having to create these for each quest anew.