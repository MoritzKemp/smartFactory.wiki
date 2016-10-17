# Exercise 1

## Q: How to decompose the "smart factory" into agents?

A First example can be seen as a mind map in the following link: [[Agents Architecture Link|https://github.com/MoritzKemp/smartFactory/blob/master/documentation/architecture/Images/Agents.pdf]]

In general to the obvious agents, you can add an agent which can schedule the robots and has complete information about the environment to relieve the robot agents. The robot agents itself can be specialized to be more effective and to avoid collisions. One robot can handle a force fitting machine and another can move the items to the delivery system for example. To go more into detail with the product itself you can add an Order Agent in addition to the customer agent which can keep track of the orders and schedule the orders itself or even decline orders which are not valid, to know which items has to be produced first. Such an agent could have a priorization system depending on money paid or time it will take to produce the complete order and so on. The robot scheduler agent can then assing the orders to the robots.

## Q: What and how should be communicated?

The agents should communicate their actual internal state and their actual plan to near agents and inform them about environment changes. For example if one of the machines is not working anymore and it is not possible to go on with the work each agent should be informed about that to be able to go into a failure state and wait until the problem is fixed by other agents which are capable of fixing the problem.

## Q: How to represent Actions, Communication of Agents, States and so on?

### Actions

For purely reactive agents the actions can be represented as a function which takes the actual environment state as a parameter to execute a certain task, which is static. An example implementation for such a reactive system is a lookup table.

For more complex agents you do need a set of perception which can be in theory all environment states which occurred from starting to run the system until the actual environment state. The action of such an agent is then represented as a resulting action of the actual internal state of the agent and all environment states. For example if the original plan is to drive through coordinates 5,5 and it happened the last 5 times that there was a crash when driving through that coordinate then the agent could react on that and replan his original schedule and take another route. This decision making can be explained as a belief update which results from the combination of old beliefs and the environment through cognitive rules defined for the agent. The execution then is defined through action rules maps which define what action is executed depending on the internalt state of an agent.

Formally an action for systems without perception it can be represented as follows.

###Stock
Action = {requestFillUpStock, monitorStock}
Environment = {StockIsFilled, StockIsEmptyNoFillUpRequested, StockIsEmptyFillUpRequested}

Action1: StockIsFilled->monitorStock
Action2: StockIsEmptyNoFillUpSent->requestFillUpStock
Action3: StockIsEmptyFillUpSent->monitorStock

    action(e) = requestFillUpStock if e = StockIsEmptyNoFillUpRequested
                monitorStock otherwise

### Communication

Communication can for example be represented by three different types of messages, which is the way it is done in the programming language "AgentO". In that programming language you have requests, unrequests and inform messages. You can see that the agents are designed not to force another agent to do an action but to negoitiate by simply asking another agent to do something or just for cooperating to fullfill a shared task whereas an unrequest can make another agent stopping an action when he beliefs that it does make sense for archieving the shared goal. Inform message are just updates for the actual environment.

In an object-oriented system. A design approach would not be to invoke a function from another class representing an agent but to send a request to the class to do something. The other agent then can decline the request if it doesn't correlate with its self interests and beliefs.

### States

States are needed for the actual internal state of an agent and for the environment it perceives and is usually implemented as a state in a (DFA) deterministic finite automaton being restricted in transitioning only to valid states.

In the smart factory application you can have following internal states for the robot.

    States{Idle, FailureState, MoveToAssemblyAidTray, PickUpAssemblyAidTray, PickedUpAssemblyAidTraySuccessfully, PickUpAssemblyAidTrayFailed,  CollectAssemblyAidTray, CollectedAssemblyAidTraySuccessfully, CollectAssemblyAidTrayfailed, MoveToStock, CollectBearing, CollectedBearingSuccessfully, CollectBearingFailed, MoveToForceFittingMachine, AssembleBearing, AssembledBearingSuccessfully, AssembleBearingFailed, MovesToDeliverySystem, DeliverBearing, DeliveredBearingSuccessfully, DeliverBearingFailed}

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