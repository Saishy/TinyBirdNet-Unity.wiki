Welcome to the first part of the tutorial series where you will learn how to make a very basic game using TinyBirdNet.  
For that I will be using the Demo game included, and will teach you what every part does and why it is necessary.

### What we gonna need?
We will be using our own derived classes of:
- [[TinyNetGameManager|TinyNetGameManager]]
- [[TinyNetPlayerController|TinyNetPlayerController]]
- [[TinyNetBehaviour|TinyNetBehaviour]]

In addition to a GameManager and SpawnPointManager, not related to networking tho.

You might be wondering if that is enough, but worry not as TinyBirdNet will take care of most things for you. From syncing scene changing, serialization/deserialization, authentication, you just worry about your game logic!

### Making our character
I would like to start with the cubes the players will move around, since the `ExamplePawn` is the script with less direct references to others.

```cs
    public class ExamplePawn : TinyNetBehaviour {
```

A `TinyNetBehaviour` is a `MonoBehaviour` who implements the interface `ITinyNetObject`, in addition, TinyBirdNet handles it's spawning, serialization, rpc, and mostly anything you need to create a new instance of it in a multiplayer game and have it automatically synced.