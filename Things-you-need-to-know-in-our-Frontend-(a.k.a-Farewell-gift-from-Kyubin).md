## React Hooks
Hooks are functions that let you “hook into” React state and lifecycle features from function components. Hooks don’t replace your knowledge of React concepts. Instead, Hooks provide a more direct API to the React concepts you already know: props, state, context, refs, and lifecycle. 
I recommend watching [this](https://www.youtube.com/watch?v=9xhKH43llhU&list=PLN3n1USn4xlmyw3ebYuZmGp60mcENitdM) youtube tutorials to learn the basics. If you prefer reading, the [React official website](https://reactjs.org/docs/hooks-overview.html) has well-written documentation for Hooks.

## TypeScript
>TypeScript has many benefits over vanilla JavaScript such as optional static typing, early spotted bugs, predictability, readability, rich IDE support, fast refactoring and so on and so forth. Long live and prosper TypeScript! 🖖

Start learning all about TypeScript [here](https://microsoft.github.io/TypeScript-New-Handbook/everything/). (I know this documentation is overwhelming but it's worth reading if you want to really learn the language.) Also, check out its [Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html), some of them are being used in our application such as `ReturnType<Type>` and `Partial<Type>`.

## Redux
>The patterns and tools provided by Redux make it easier to understand when, where, why, and how the state in your application is being updated, and how your application logic will behave when those changes occur.

Not familiar with Redux? check out their official website [here](https://redux.js.org/tutorials/essentials/part-1-overview-concepts).

#### Redux Toolkit
>Redux Toolkit is suggested as best practice, simplifies most Redux tasks, prevents common mistakes, and makes it easier to write Redux applications.

This is the core library that we use in our application to basically handle all the Redux stuff such as creating reducers, actions, and selectors using their [createSlice](https://redux-toolkit.js.org/api/createSlice) API. Please note that our code structure is based on their [advanced](https://github.com/reduxjs/redux-toolkit/blob/e85eb17b39a2118d859f7b7746e0f3fee523e089/docs/tutorials/advanced-tutorial.md) tutorial.

Want to know how we can mutate state in our reducers?(Typically you shouldn't), check out this [link](https://redux-toolkit.js.org/usage/immer-reducers).

## React Router
>React Router is the standard routing library for React. It has a simple API with powerful features like lazy code loading, dynamic route matching, and location transition handling built right in.

To learn more about the usage of this library including their declarative component API, check out their documentation [here](https://reactrouter.com/web/guides/quick-start).

#### Detecting Location Change


#### Code Splitting (Future work)


## Authentication with Keycloak
#### Fetching keycloak-js

## Material UI
We are using [Material-UI](https://material-ui.com/) as building blocks when implementing components. So whenever you create a new component, check out their built-in components to start with.

#### Hook API for styling
We are using their styling hook api called [makeStyles](https://material-ui.com/styles/basics/#hook-api) to style our components. It has many benefits including theme nesting and dynamic styles based on props. 

The following code snippet demonstrates the hook can grab a theme color that's been initialized in `web/src/app/App.tsx` and set properties based on props passed on to the hook in the component.
```
// web/src/components/ErrorMessage.tsx
const useStyles = makeStyles(theme => ({
  root: {
    color: theme.palette.error.main,
    marginTop: (props: Props) => props.marginTop,
    marginBottom: (props: Props) => props.marginBottom
  }
}))
```

#### Nesting selectors
Use [this](https://material-ui.com/styles/basics/#nesting-selectors) trick if you need to modify certain properties in Material-UI components. Use this file as a reference as well `web/src/features/fireWeather/components/WxDataForm.tsx`.


## Storybook

## Tests
#### Cypress & Coverage
#### Jest

## Graph Plotly.js

## Map with Openlayers