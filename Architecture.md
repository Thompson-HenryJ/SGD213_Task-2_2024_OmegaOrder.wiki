# Architecture

## Architectural Options

### Option 1: Entity-Component-System (ESC)
Separates gameObjects into three. These are Entities, which are core objects. Components, which encapsulate specific behaviours or properties of entities. Finally systems which are responsible for processing and acting upon entities with their components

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


### Option 3

---

## Game Objects and Variables
* [Game Object](Game-Objects)
* [Game Variables](Game-Variables)

---

## User interface
* [Input Mappings](Input-Mappings)