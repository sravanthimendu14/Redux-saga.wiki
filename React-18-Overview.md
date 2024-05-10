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
