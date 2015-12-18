Persistent actors are part of [Akkling.Persistence](https://www.nuget.org/packages/Akkling.Persistence/) package, which utilizes features of Akka.Persistence like eventsourcing to build reliable persistence layer on top of the actors. To create persistent actor you can use following functions:

- `spawnPersist (actorFactory : IActorRefFactory) (pid : PID) (fn : Eventsourced<'Command> -> Behavior<'Command>) : IActorRef<'Command>` - spawns persist actor. Unlike actor's name, [pid] must be provided and it's used as identifier to bind an actor to stream of events, it produces.
- `spawnPersistOpt (options : SpawnOption list) (actorFactory : IActorRefFactory) (pid : PID) (fn : Eventsourced<'Command> -> Behavior<'Command>) : IActorRef<'Command>` - spawns persist actor with spawn options exposed.
- `spawnPersiste (options : SpawnOption list) (actorFactory : IActorRefFactory) (pid : PID) (fn : Expr<Eventsourced<'Command> -> Behavior<'Command>>) : IActorRef<'Command>` - spawns persist actor with spawn options exposed and ability to deploy that actor remotely.

Go to [examples](https://github.com/Horusiath/Akkling/blob/master/examples/persistence.fsx) to see, how to create persistent actors using Akkling F# API.

### Persistent views

In addition to persistent actors, you can define so called view. View is connected with some persistent actor's event stream, however it works in read-only mode. You can use many different views to replay different read models from the same event stream:

- `spawnView (actorFactory : IActorRefFactory) (pid : PID) (viewId : PID) (f : View<'Message> -> Behavior<'Message>): IActorRef<'Message>` - spawns persistent view. [pid] is event stream identifier of correlated persistent actor.
- `spawnViewOpt (options : SpawnOption list)  (actorFactory : IActorRefFactory) (pid : PID) (viewId : PID) (f : View<'Message> -> Behavior<'Message>): IActorRef<'Message>` - spawns persistent view with spawn options exposed.
- `spawnViewe (options : SpawnOption list)  (actorFactory : IActorRefFactory) (pid : PID) (viewId : PID) (f : Expr<View<'Message> -> Behavior<'Message>>): IActorRef<'Message>` - spawns persist view with spawn options exposed and ability to deploy that view remotely.