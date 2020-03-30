# C# Scripts
`HumanBase` is the Base Class for both Humans and NPCs. It implements the infection cycle and handles drawing of the Human's Sprite Graphic.

### Public Members: 
* `Condition`: `HumanCondition` Enum Type, can be `WELL`, `INFECTED`, `ILL`, `DEAD` or `RECOVERED`.

### Public Members accessible from the Unity Editor:
* `InitialCondition`: String, the condition this Human is in at the beginning of the simulation
* Sprites: One Sprite for every condition

The `Player` class right now only handles inputs. At the moment, the `NPC` class implements no functionality at all.

# Prefabs
Inside the *Prefabs* folder, The *DefaultNPC* and the *Player* prefabs are located.

# Collision and Infection

Every human has two colliders: The Circle Collider directly attached to the *DefaultNPC* or *Player* GameObject handles physical collisions in junction with the Rigidbody2D. The collider attached to the *InfectionTrigger* GameObject is configured as a **Trigger Zone** around the human: The infection radius. Associated with this infection zone, the `InfectionTrigger` script is attached.

![](https://github.com/youvsvirus/youvsvirus-unity/blob/documentation/doc/infectionRadii_1.png)

If human B enters the infection radius of human A, `OnTriggerEnter` of A's `InfectionTrigger` is called. If A is infected, it might now infect B.

![](https://github.com/youvsvirus/youvsvirus-unity/blob/documentation/doc/infectionRadii_2.png)

If A enters the infection radius B, `OnTriggerEnter` is called on B. Since B is not infected, this won't have any consequences.

![](https://github.com/youvsvirus/youvsvirus-unity/blob/documentation/doc/infectionRadii_3.png)

Humans do not need to physically collide to infect each other, they just need to move into the infection radius of an infected human.

The infection radius can be changed in Code by calling `InfectionTrigger.SetInfectionRadius()`. 