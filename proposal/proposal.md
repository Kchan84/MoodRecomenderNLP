Mood-Based Activity and Place Recommendation System
**Overview**
For this project we want to build a text classification model
that takes a user's mood as a free-text query 
and recommends activities, places, and plans that best match how they are feeling. 
For example, a user might type something like "Something with music and drinks" 
and the system would recommend relevant activities or nearby places that fit that mood.
We think this is a cool intersection of NLP and recommendation systems because it combines 
mood detection as a text classification task with a place and activity recommendation engine.

**Related Work**
Prior work has shown that mood can be effectively used as a basis for recommendation systems. 
Ranasingha and Silva (2023) demonstrated a hybrid approach combining collaborative and content-based 
filtering to recommend songs based on user mood. We want to adapt this core idea to activity and place recommendation 
instead. The key thing that makes our project different is that rather than taking mood as a direct structured input, 
we want to treat mood detection itself as a text classification problem, where the system has to infer the user's 
emotional state from a free-text query. We think this adds an interesting NLP challenge on top of the recommendation task.

**Measuring Success**
We plan to measure success in two parts. First, how accurately the model classifies mood from a free-text input. 
Second, how relevant the recommended activities or places are to the detected mood. We will evaluate classification 
accuracy on the mood detection component and potentially gather user ratings on the quality of the recommendations 
to see how well the system is actually doing.

**References**
S. S. Ranasingha and T. Silva, "Personalized Mood-Based Song Recommendation System Using a Hybrid Approach," 
2023 Moratuwa Engineering Research Conference (MERCon), Moratuwa, Sri Lanka, 2023, pp. 66-71, doi: 10.1109/MERCon60487.2023.10355387.
