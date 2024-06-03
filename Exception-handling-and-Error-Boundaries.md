Link: https://builtin.com/software-engineering-perspectives/react-error-boundary

### Error Boundary:
### WHAT IS AN ERROR BOUNDARY IN REACT?
An error boundary is a React-specific feature that wraps a component and prevents any errors from spreading to other parts of the application and crashing it. 

**Key Concepts of Error Boundaries**:

* **Component Class:** Error boundaries must be class components. Functional components cannot be error boundaries.
Lifecycle Methods:
* **static getDerivedStateFromError(error)**: Used to update the state so the next render shows a fallback UI.
* **componentDidCatch(error, errorInfo)**: Used to log error information.

### When Should You use error boundary?
1. To protect critical components from crashing the entire application.
2. To handle errors in asynchronous operations, such as network requests.
3. To log error information to help you identify and fix errors in your code.

### Limitations of Using Error Boundary in React:
1. Error boundaries can’t catch all errors.
2. Error boundaries can make it difficult to debug errors. 
3. Error boundaries can’t catch errors that occur in event handlers such as onClick and onChange.

### When Should You Use Try...Catch?
* To handle errors in specific blocks of code.
* To handle errors in event handlers.
* To handle errors in server-side rendering.

**Key Differences and Complementary Use**

* **Exception Handling:** A language-level feature used for managing errors within the scope of functions or blocks of code. It deals with errors at the level of code execution and is not specific to any framework or library.
* **Error Boundaries:** A React-specific mechanism that deals with errors at the component level. It ensures that errors in the component tree do not crash the entire application and provides a way to display a fallback UI.

