# React Experience Book

This page will contain everything related to react. like best practices, advanced topics, interview Q&A, optimization topics, and more

## Table of content
- [Performance Optimization](#performance-optimization)
  - [Re rendering optimization](#react-re-rendering-optimization)

# Performance Optimization
## React Re Rendering optimization

5 Topics that can be considered for re-rendering performance optimization

**react component will be re-rendered on every state or props change happened:**
- that's why we use useState to store the data inside the component and manage the values of the state so on every change on the state the component will be re-rendered to respect the changed data and display it properly
- the cases that are mentioned below need to be aligned with your need, so based on the scenario that you're developing the component for the proper enhancement should be applied, and below are 5 main topics we can consider in preventing unnecessary re-rendering for the component

### useMemo and useCallBack
remember that not every time you can use these two methods as sometimes it might add more cost in your entire process if you don't need really to use it, you need always to compare the cost of memoization with the cost of the real function or value

### API call optimization with react query
React-Query](https://www.npmjs.com/package/react-query) - this package has a hook called useQuery , which can be used to cache every network request, every time you request a data the hook will get a copy of the cashed data and compare it with the data fetched then only if the data got changed it will provide the new version of the data to the component that causes at the end a re-render , but if the data is the same nothing gonna be changed

### Creating Memoized Selectors with Reselect
[Reselect](https://www.npmjs.com/package/reselect) is a third-party React library for creating memorized selectors. It is commonly used with Redux stores and has amazing features to reduce unnecessary re-renderings.

Reselect selectors are capable of computing derived data.
Reselect selectors do not recompute unless their arguments are changed.
They can be used as inputs to other selectors.

Here, the createSelector takes 2 selectors as the input and returns the memoized version. Selectors will not be computed again with this memoized version until the values are changed.

[reselect](https://www.npmjs.com/package/reselect)

### Replace useState() with useRef()
we use the useRef() Hook,so we can track the state changes without causing component re-renderings.

### Using React Fragments
React force you to wrap the entire component elements in a single parent wrapper, if that is not necessary you need to consider using fragment as it will have less performance cost in the implementation specially when you have a large scale app