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

## Implementation as BDI-Agents

### Beliefs
* own position as numerical coordinates
* current order placement
* activity of all other agents
* position of all other agents
* position of all machines/workplaces

### Desires
* Deliver force fitted  bearing
* Deliver only bearing box

### Intentions
* Plan 1: Deliver force fitted bearing
    * Plan 1.1: Collect components
    * Plan 1.2: Fit bearing and bearing box into assembly aid tray
    * Plan 1.3: Force fit bearing and bearing box
    * Plan 1.4: Put force fitted bearing box into delivery box
* Plan 2: Deliver bearing box
    * Plan 2.1: Get bearing box from inventory
    * Plan 2.2: Put bearing box into delivery box
