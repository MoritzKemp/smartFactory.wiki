# Exercise 1

## Q: How to decompose the "smart factory" into agents?

[[Agents Architecture Link|https://github.com/MoritzKemp/smartFactory/blob/master/documentation/architecture/Images/Agents.pdf]]


## Q: What and how should be communicated?

## Q: How to represent Actions, Communication of Agents, States and so on?

## Q: Coordination vs. Cooperation?

| Coordination  | Pros | Cons |
| ------------- |:-------------:|-------------:| 
||one master which coordinates a set of agents is effective because the robots can be simpler and more reactive  |one master leads who controls everything is not reliable, if it crashes the whole system will crash
||the robots don't need to memorize the last steps for their planning if a coordinator tells them what to do or the system itself is built to have predictable agents which don't need to communicate | if the coordination of the agents in a system are bad it can be necessary to implement good cooperation capabilities to be able to adapt when having system failures, which will occur more often on a bad coordinated multi agent system 
||      |   

### VS

| Cooperation  | Pros | Cons |
| ------------- |:-------------:|-------------:| 
||a system with much sensefull cooperation between agents can optimize shared tasks and goals   | permanent cooperation between agents can be time consuming and too complex for static environments or systems with the possibility to access the complete environment most of the time
||sometimes information about the environment is only accessible from agents in a certain radius (direct contact, sensors) which can make it impossible to design a global master scheduler agent| without any coordinator agent it is more difficult to create a coherent total behaviour of the system  
||      |


Looking at