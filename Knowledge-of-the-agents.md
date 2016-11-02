## Question: Which knowledge should agents have?

The knowledge of an agent consists of
* beliefs about his environment
* goals he commit to
* possible actions he can perform

There are different agent architectures to model
the knowledge of agents:

* logical representation
* purely reactive 
* Belief-Desire-Intention (BDI) architecture
* layer architecture

## For current use case

### Logical representation
More a theoretical concept than for
practical usage. Too complex and slow.

### Purely Reactive Architecture
Nice modelling of goals, especially if there
is a hierarchy where one goal needs to be achieved
first to achieve an overall goal. High complexity if
there too many goals because choosing the right
priority isn't easy.
Most sufficient for simple use cases and for fast
changing environments. Not suitable for complex 
goals and agent organisations.
 
### Layer architecture
TODO

### BDI architecture
More complex decision process, but provides a good theoretical 
framework to model beliefs, desires and intentions. There
are several practical implementations of this architecture like
PRS and JASON.
__
## Implementation as BDI-Agents

### Beliefs
Beliefs
* own position as numerical coordinates _pos(self, x-Cord, y-Cord)_
* position of all other agents _pos(agent_name, x-Cord, y-Cord)_
* position of all machines/workplaces _pos(machine_name, x-Cord, y-Cord)_
* current order placement _order(force_fitted_bearing)_ or _order(bearing_box)_
* activity of all other agents _activity(agent_name, activity)_ 

Sources of beliefs
* other agents trough communications _source(agent_name)_
* sensing _source(percept)_
* customer _source(customer)_

Initial belief base:
_pos(self, 0, 0)[source(self)]_

### Desires / Goals
* Deliver force fitted  bearing
* Deliver only bearing box

### Intentions / Plans
