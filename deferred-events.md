The twine interactivity is based on action - reaction. The player clicks on a link and a passage is shown.  
You might also add randomness to those passages through executed scripts that change whats printed to the screen.  
But what I too want to do are intercepting events that can occur "somewhere" and "sometimes". Here are some example what I mean:  

Hair grow
*  you have drunk a hair tonic that improves your hair grow rate. The hair will grow slowly, not in a burst.
*  a week later, after waking up, there should now a "your hair has grown"-messages presented to the player and maybe some variables set
*  after the player is done with the message, he continues the game as usual
*  this is just a quality-of-life event; nothing would go wrong if the player misses the message. But it would be disturbing to get "your hair has grown"-messages in the middle of a fight  

Nemesis is following you
*  one of those guys you have been beating up in the dungeons is following you now, waiting for his chance of payback
*  the player will get reminders that someone is following him and at some point a fight is inevitable.
*  the defeat of the nemesis unlocks story-progress, the game continues where you are
*  the event should only trigger at certain locations (not in civilized areas) and maybe other conditions

We have to be careful about this:
*  there could be multiple events pending at the same time, some of them might be less important then others. 
*  if we only display the most important one, there might be events that are so unimportant that they are never shown
*  we need to tag passages somehow to make the event aware if its ok to run or not. 
*  we should not intercept an ongoing event; f.e. the "hair grow"-messages should not pop up in a middle of a discussion with an NPC

F.e. the flow of passages for hair-grow could look like that:  
[drink hair tonic]->[tonic doesnt work?]->[go to...] ...several days later...->[go to sleep] -> [wakeup] *! -> [take breakfast]  
At the point *! we need to run the deferred event. Instead of showing [take breakfast], only [Next] is displayed and if the player clicks it, the events passage is shown. After clicking [Next] again, he returns to [wakeup].
  