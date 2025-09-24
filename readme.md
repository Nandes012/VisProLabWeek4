# Ephemeral State VS App State

The differences between Ephemeral State and App State is:
 1. Ephemeral is managed inside a single widget using 'setState', while App is managed outside individual widgets using state management solutions like:
   - `scoped_model`
   - `provider`
   - `Riverpod`
   - `Bloc`
 2. In Ephemeral, if the widget is destroyed, the state is lost aswell, while App state persist across widget rebuilds and navigation within app.
 3. In Ephemeral, each widget manages its own copy of state independently, while App use Multiple widgets across different parts of the app can access and update the same state.

 # The Advantages of App State
 1. Consistency: one change is reflected across the whole app.  (adding an item updates cart badge, cart page, and checkout all at once).  
 2. Persistence across navigation : state survives when moving between screens. 