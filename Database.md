## Entity Relationship Diagram
### Sprint 0
For our first sprint we only have one entity (user) with 3 atributes. This happened because we wanted to use the first sprint to build the sign in and sign up features. The motivation of it, is to guarantee that in the next sprints we would be able to build users to link the created and played challenges to.

![FieroERD-sprint0](https://user-images.githubusercontent.com/37344488/177851196-af721144-23a4-4f7c-8aec-82c997bb9770.png)


### Sprint 1
<p>The focus on sprint 1 is the quick challenge's implementation. Therefore, we added the quick challenge table. Which are disputed between N teams, composed by N users.</p>
<p>There are 3 types of mechanics for quick challenges: </p>
1. Amount: As an example we could imagine that who makes 10 cakes first, wins. (TYPE="amount", GOAL=10 and GOAL_MEASURE="cakes");<br/>
2. ByTime: As an example we could imagine that who makes more cakes in 3 hours, wins. (TYPE="byTime", GOAL=3 and GOAL_MEASURE="hours");<br/>
3. Best of (3 or 5): As an example we could imagine that who wins 2 matches of soccer first, wins the challenge (TYPE="bestof", GOAL=3 and GOAL_MEASURE="rounds".<br/>

![FieroERD_sprint1](https://user-images.githubusercontent.com/37344488/179624210-2c88e7e2-1435-4fcb-bb0f-99217dc38680.png)


### Sprint 3
<p>From Sprint 1 to 3, we just made some small adjustments. The team saw some incompleteness and we added 5 columns to overcome it:</p>
1. We had to add the column ONLINE (bool) to the table QUICK_CHALLENGE, to describe if the challenge is played in online mode where many devices are used, or offline mode where only one device is used for multiple people;<br/>
2. We had to add the column ALREADY_BEGIN to the table QUICK_CHALLENGE, to know when the challenge still receiving players to participate, or when it already started to receive score inputs;<br/>
3. We had to add the column MAX_TEAMS to the table QUICK_CHALLENGE, to control the number of teams that can join a challenge;<br/>
4. We had to add the column BEGIN_DATE to the table TEAM_USER, to know when the user started its timer and control his score inputs based on this date for challenges of the category ByTime.<br/>
5. We had to add the column BOT_PICTURE to the table TEAM_USER, to know which picture (by name) was assigned to that bot in offline mode.<br/><br/>

<p>It is also important to mention that we added an arrow to express the already existent relation between the table QUICK_CHALLENGE and its creator (OWNER_ID) from the USER table.</p>

![FieroERD_Sprint3](https://user-images.githubusercontent.com/37344488/182925468-db32174a-f389-4c34-a589-ce06a4125408.png)
