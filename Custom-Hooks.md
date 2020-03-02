## What is a custom hook?

- Custom Hooks are a mechanism to reuse stateful logic (such as setting up a subscription and remembering the current value), but every time you use a custom Hook, all state and effects inside of it are fully isolated. How does a custom Hook get isolated state? Each call to a Hook gets isolated state.



## Can a hook return a component?

- yes, its fine. but the more “UI” your hook returns, the less reusable it will be. 
but by their nature hooks are suited to coordinating behavior, while components express UI
