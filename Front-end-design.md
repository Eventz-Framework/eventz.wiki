# Overview
At a high level, the front end design is quite simple:

The `React Components` trigger UI events which the `Client` sends as `Commands` over a websocket to the `Gateway`. The `Gateway` responds to the `Client` with `Events` that are handed to the `EventHandler` to process. The `EventHandler` takes the `Application State` and applies the `Events` in sequence. Since the `Application State` is a `Mobx Observable` and the `React Components` are `Mobx Observers`, the view updates automatically as the state is changed.

[[images/front-end-architecture.png]]