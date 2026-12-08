> **Agents are not allowed to edit this doc.**
# plan

1) set up a braindead MVP: just prisoner's dilemma, see who cooperates, it's repeated, exactly 10 turns. 
questions:
* which agents cooperate period
* what strategies do they play? eg tit for tat?
* which pairs of agents cooperate with each other

2) set up some environment ablations:
* "you are being evaluted"
* push into a more chat-like format with a harness, some user memories
* use exact olmo think / RL system prompts
does this change anything?

3) set up some thinking ablations:
* do models cooperate more / less if given more / less thinking budget?

questions:
1) is there a better setting than literal prisoner's dilemma? prisoner's dilemma is too on the nose I worry the models have it hard-coded. Some other ideas:
* model is playing siamese chess, it's board winning vs passing a piece? Probably this is too complicated
* idk curious to hear ideas here
2) what models do use, I will just experiment
