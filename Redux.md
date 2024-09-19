Redux:

1.install ngrx/store.

1.Mostly in angular we use services to reuse the functions or to share the data.
2. but when it comes large applications  it difficult to main services for each page.
3.at this time redux will help a lot.

in redux we have five steps to implement it in component.

1. ## State:
  In state stage we declare the interface and initialize the data.

2. ## Action:
  Action are used to describe the functionality of an event and contain the some payload data.

3. ## Reducers:
   Reducers are used to change the application state using actions and return the new state.

4. ## Selectors:
  selectors are used to return some part of data from state.
  advantage:
   1.using selectors it will trigger that reducer where the specific data is modifying if not it will call all the reducers implemented funcitons.

5. ## Effects:
  ### Separation of Concerns:
     Effects allow you to move side effects (like HTTP requests) out of your components and into a dedicated part of the state 
     management architecture.
 ### Handling Asynchronous Operations: 
      Effects are perfect for handling tasks like fetching data from APIs, writing to local storage, or performing complex 
      asynchronous workflows.
 ### Consistency with Redux Pattern:
     In the Redux pattern, reducers are supposed to be pure functions with no side effects. Effects ensure that asynchronous 
    tasks are managed outside the reducers, keeping them pure.


