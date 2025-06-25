This guide relies on the other guides, so please look into "[Create Quests](https://github.com/Nyntex/UE5_QuestSystem/wiki/Create-Quests)" before going forward.<br>
Now that we got that, let's begin.

These 3(/4) things are needed in order for quests to work:
- Unlock
- Accept
- Initialize
- Start
- (a place to receive their rewards, you can of course let the quest give out the rewards instantly, that's one way of doing it)

Let's say we have an actor that unlocks the first quest, how does he do that?
Simple, he grabs the QuestSubsystem and tells it to unlock a quest for the controller, in our case, the player.

<img src="https://github.com/user-attachments/assets/934ac5a1-c802-4e4a-bb78-0d260bbf02e4" width=40%></img>

---

### 1. Unlock

To unlock you have 2 ways, for now:

<img src="https://github.com/user-attachments/assets/7bc12134-7cc6-4fcf-82a1-4e481a903d0c" width=40% alt="Method 1"></img>
<img src="https://github.com/user-attachments/assets/1cd17250-ad26-4cb0-bd53-7be899b59689" width=40% alt="Method 2"></img>

If you'd have a reference to a quest you could unlock the quest directly, but this is the intended way, you will usually only use one of these two, they do the same thing under the hood.

---

### 2. Accept

Now what does this do? If a quest can only be accepted if you have special equipment or you receive specific items when you accept the quest this is where you'd do that.
We do the same thing as before, but instead of using "Unlock" we use "Accept".

<img src="https://github.com/user-attachments/assets/de98aed7-b0be-4aa5-bfc7-e445b0619ea8" width=40% alt="Method 1"></img>
<img src="https://github.com/user-attachments/assets/1ffce83d-f79b-41ae-b3d8-3410abb4fc60" width=40% alt="Method 2"></img>
---

### 3. Initialize

We do the same thing as before, but instead of using "Unlock" we use "Initialize".
You might ask yourself "Why do we need to initialize the quest?", and you have all rights to do so. You can overwrite the behavior of quests and go straight to start if that's more what you want, but for some cases it's useful to get things ready and loaded before things can start, like level loading, or construction of big objects or creatures, things you want to have ready and don't want to freeze up your game, it can also be grabbing references or data from objects that will no longer exist once the quest starts because the level gets changed and you won't be able to receive the data afterwards. <br>Anyways, there are many reasons you might want or don't to have this step so we might as well use it.

<img src="https://github.com/user-attachments/assets/151648c7-1b53-44b7-80dc-8b34d00bd818" width=40% alt="Method 1"></img>
<img src="https://github.com/user-attachments/assets/29904243-9fa4-4c1e-a9ef-b0544ddff840" width=40% alt="Method 2"></img>

---

### 4. Start

And yet again, we do the same thing, but now we use "Start".
Starting the quest does a check if any objective requires tick and if it does the quest itself will tick and let that objective tick as well. The objective that ticks must have a call to parent method inside it's "StartObjective" method in order for it to bind to the tick. Objectives that don't have "ShouldTick" enabled won't tick, obviously.

<img src="https://github.com/user-attachments/assets/2b9af3a1-8e08-43c1-b09f-f2cc1e7f73de" width=40% alt="Method 1"></img>
<img src="https://github.com/user-attachments/assets/07733f5f-666b-4991-92b5-36be19219c62" width=40% alt="Method 2"></img>

---

## Add Progress

The quest is running now, objectives should track their progress...<br>
But how do I add progress to a quest? <br>
Again, there is no right way of doing things, but one way would be to have the objective track it's own progress.<br>
Another would be to use "QuestProgressionObjects" which will add progress to an objective type, meaning a singular QuestProgressionObject can modify multiple objectives at once.

In this example I have a quest that has a time limit and when I add progress the timer will, in this case, decrease by delta time. 
<img src="https://github.com/user-attachments/assets/51929664-3cc3-41c7-b906-12b68297e4e1" width=80%></img>

In this specific case it'd be wise the quest progresses itself and if you'd want to use the progressor the objective should specify that it should add the progress to the quest that owns the objective and the progressor should get consumed, meaning it gets destroyed after being used once. However, for things like time it wouldn't be too performant to create and destroy a progressor, or multiple, during each frame so you might want to look into other methods.



   

