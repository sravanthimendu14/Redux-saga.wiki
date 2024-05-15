### React 18 New Features 
* Concurrent Features
* Transitions           
* Suspense on the server


### React 18 Improvements
* Automatic Batching
* Better Rendering
* Performance

###  Automatic Batching:

In React, batching helps to reduce the number of re-renders that happen when a state changes, when you call setState. Previously, React batched state updates in event handlers

![image](https://github.com/sravanthimendu14/React-Vite/assets/155073505/1e75b6c3-83fc-4bd2-9e35-d6fbd1b9f336)

However, state updates that happened outside of event handlers were not batched. For example, if you had a promise or were making a network call, the state updates would not be batched. 

![image](https://github.com/sravanthimendu14/React-Vite/assets/155073505/84fc1643-20a9-4a7d-9a4c-3fd985dbb732)


**Concurrency:**
In React 18 with concurrent rendering, React can interrupt, pause, resume, or abandon a render. This allows React to respond to the user interaction quickly even if it is in the middle of a heavy rendering task.

Before React 18, rendering was a single, uninterrupted, synchronous transaction and once rendering started, it couldn’t be interrupted.

Concurrency is a foundational update to React’s rendering mechanism. Concurrency allows React to interrupt rendering.

**Transitions:**
Transitions can be used to mark UI updates that do not need urgent resources for updating.
You can mark updates as non-urgent by using **startTransition**

These non-urgent updates are called transitions. By marking non-urgent UI updates as "transitions", React will know which updates to **prioritize**. This makes it easier to optimize rendering and get rid of stale rendering.

![image](https://github.com/sravanthimendu14/React-Vite/assets/155073505/d7f31a4e-db8e-4531-811d-35fe9e972ebd)


