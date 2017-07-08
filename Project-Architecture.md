# Project Architecture (WiP)

The project uses an [Entity-Component-System](https://en.wikipedia.org/wiki/Entity%E2%80%93component%E2%80%93system) architecture, powered by the [Entitas](https://github.com/sschmid/Entitas-CSharp) library.

Entity-Component-System is a data-oriented approach. That means the entire state of the game is data, and various kinds of logic perform operations on that data. 

## The Data

The game state is a set of **entities**. Each entity is nothing more than a bag of **components** of different types. Each component is a object whose sole purpose is storing data. A component has no business logic, apart from maybe a few methods to help working with the data it's storing. Think how `Vector3` is just a `struct` with three floats, but has handy properties like `magnitude` to simplify working with it. 

Here are a few example entities:

This is a static piece of scenery:
- TransformComponent
- GameObjectComponent

This is a player character:
- TransformComponent
- RigidbodyStateComponent
- PlayerComponent
- HandheldComponent
- IdComponent
- GameObjectComponent

Notice how both entities are of the same type, but represent completely different *things* just by having different components.

## The Logic

To be written... 
