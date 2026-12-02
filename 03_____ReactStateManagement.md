What is State in React?  
State is data that a component manages and that can change over time.

When state changes, React can re-render the component to display the updated UI.

Remember these principles:
1. State belongs to a particular component (or is shared through mechanisms such as context or external stores).
2. State persists between renders.
3. Updating state schedules a re-render.
4. Never directly mutate state.
5. State updates may be batched by React.
6. State is private to the component that declares it, unless shared through other mechanisms.