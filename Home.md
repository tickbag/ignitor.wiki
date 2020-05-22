Ignitor is a project to establish an opinionated framework for developing a Blazor WebAssembly project.

Blazor sets out a number of concepts and ways of dealing with UI Components, one and two way binding and even hints at State Notification but is reasonable quiet on how the application should hang together as a whole.

This is where Ignitor comes in.
It's an architectural approach and a library of interrelated tools to achieve that architecture.

# Features
- Contextual, Immutable State management
- Data isolation when working with data or view models (changes you make to the data won't affect the State)
- Contextual State Change notification
- Action dispatching framework

# Architecture
The basic app architecture in Ignitor is similar to Flux, in that Components fire off Actions that are Handled by code (business logic) which then updates State.

When the State is updated, Components are notified and reload the changed State (possibly causing a re-render).

![Basic Architecture](https://github.com/tickbag/ignitor/wiki/images/basic-architecture.png)

In order to maintain this one-way circular flow through the app several requirements are enforced:
- Access to the State is split into Read and Update. Typically a Component will get a State reader via the `.GetState()` method, whereas an Action handler may want a State updater (via `.GetUpdater()`).
- All data in the State is Immutable. You might read data out of the state, and try to change but you can't. You can only change the state, bby using the Update mechanism.
- All data on the move is Immutable. By on the move, we mean moving from the Component to the Action handler, the Action handler to the State, and the State to the Component. This includes the actual State data and any Action or Event objects.
  - In addition, code should try to leave the data in an Immutable (read-only) state as much as possible.
- You can mutate (change) data as much as you like in the Component or the Action handler. Don't worry about your changes, the data is isolated and won't affect anything else until you want it to.
- The State (and View) models are created using simple object constructs and kept as flattened as possible. No deep object graphs please.
  - This means:
     - One-dimensional Arrays rather than Lists
     - Dictionary's should become their own state where possible
     - All models are concrete - no interfaces please
     - All models are read/write - might seem counter intuitive, but Immutability is handled outside of the model.
     - All models have parameterless constructors
     - Self-referenced objects and recursive object graphs are ***prohibited***. Turn the links into Id's and give them their own state

The architecture of Ignitor allows for contextual state to be maintained at a component level. This means one or more components can define a shared state that is isolated from the Global Application State.

In fact the whole circular flow operates conceptually at both the Component context level as well as the whole application level.

![Advanced Architecture](https://github.com/tickbag/ignitor/wiki/images/advanced-architecture.png)


## Hey, I like using Hooks on React
No problem.

Hooks provide you with a simple mechanism for accessing state for a component. Ignitor can be used in a similar way.
Just inject the State you want and you have access to the `GetState()` and `GetUpdater()` methods to do any State manipulation you like.

Just ensure that you only update State when an Action happens (like clicking a button or tabbing off), and you can shortcut the entire flow mentioned above while still actually adhering to it!
