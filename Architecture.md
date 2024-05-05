# Architecture

## Architectural Options
<!--- Description of all assessed architectural options and their pros and cons. --->

### Option 1: Entity-Component-System (ESC)
Separates gameObjects into three categories. These are _Entities_, which are core objects. _Components_, which encapsulate specific behaviours or properties of entities. Finally _Systems_ which are responsible for processing and acting upon entities with their components

#### Pros
* Efficient memory management
* CPU cache utilisation (For enhanced performance)
* For larger scale & computationally intensive games

#### Cons
* Learning curve for unfamiliar developers
* May be too complex & overload of work necessary


### Option 2: Data-Oriented Design (DOD)
To optimise the processing of data. By providing efficient data storage & processing it results in improved overall performance. While also significantly improving memory access efficiency, faster data processing and overall performance gains.

#### Pros
* Better data processing, by optimising memory access & CPU cache utilisation
* Suited for games with large datasets or rapid data processing
* Optimising the memory access efficiency which results in improved overall performance.

#### Cons
* A fairly large learning curve, developers need to understand and familiarise themselves with data-oriented design principles & techniques
* Requires a different more special approach toward problems solving & system design, which can be challenging


### Option 3: Component-Based Architecture (CBA)
This is Unity’s encouraged architecture and it's because of the design philosophy. Where gameObjects are composed of components representing specific functions. Components encapsulating behaviours of said objects, for example the rendering, physics or scripting log. 

#### Pros
* An increased amount of potential code reusability (_Inheritance_)
* Share behaviours among objects
* Plus a very flexible & customizable structure

#### Cons
* Large number of components can introduce complexity within the project requiring developers to consider the implications on organisation and maintenance on the projects code. 
The use of abstract classes and interfaces allows developers to more readily understand the interactions between components. 
* Performance optimisation won’t be at the same level as some of the more specialised architectures.


### Option 4: Service-Oriented Architecture (SOA)
Structured to manage effective communication between different systems. Systems are treated as a service and these are capable of performing very specific functions, all while interacting with other systems. 

#### Pros
* Benefits from the inter-system communication by providing well-defined interfaces & communication channels
* Large scale & complex games where various subsystems are required to work together without fail and problems
* Allows for independent development & scalability because of the provided structure

#### Cons
* Potential problems of unwanted complexity, proliferation of services and interfaces
* Abstraction levels may be high, challenges in system maintenance & performance optimisation

---

## Chosen Architectural Option

Component-Based Architecture (CBA)

This is Unity’s inherently encouraged architecture and it's because of the design philosophy. Where gameObjects are composed of components representing specific functions. Components encapsulating behaviours of said objects, for example the rendering, physics or scripting log. 

This architectural option has been selected as this is not only the encouraged architectural form by unity, but also the most used option by our team allowing us to utilise our prior knowledge and experience to complete this project effectively within our given time frame.

* [UML Diagram](UML-Diagram)
* [Game Play Flow Chart](Game-Play-Flow-Chart)

---


## Game Objects and Variables

* [Game Objects](Game-Objects)
* [Game Variables](Game-Variables)

---

## Important Game Events

* [Player Character](Player-Character)
* [Enemy Character](Enemy-Character)

---

## User interface
* [Input Mappings](Input-Mappings)

---

<!--- Link to home page of document --->
[Home](Home)