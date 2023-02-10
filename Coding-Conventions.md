# Front-End Coding Conventions

Resources:

- [React Best Practices – Tips for Writing Better React Code in 2022](https://www.freecodecamp.org/news/best-practices-for-react/)
- [Functional style and how it compares to other approaches](https://blog.sessionstack.com/how-javascript-works-functional-style-and-how-it-compares-to-other-approaches-8a1398c73919)
- [Understanding Immutability in JavaScript | CSS-Tricks](https://css-tricks.com/understanding-immutability-in-javascript/)
- [JavaScript Immutability](https://immutable-js.com/)

## Naming conventions

- Component’s names should be written using pascal case and use the `jsx|tsx` file extension:

  - `Header.jsx`
  - `HeroBanner.tsx`
  - `CookieBanner.tsx`

- Non-components (Pure functions and helpers) should be written using camel case and use the `js|ts` file extension:

  - `myUtilityFile.js`
  - `cookieHelper.ts`
  - `fetchApi.ts`

- Unit test files should use the same name as their corresponding file and use the js file extension:

  - `CookieBanner.ts`
    - `CookieBanner.test.ts`
  - `fetchData.js`
    - `fetchData.test.js`

- Component props' name should be camel case unless they are data-driven (especially related to service data). In other words, when mapping data from internal services to props, match the object keys returned from the fetch. Otherwise, they should be camel case.
  - `className`
  - `onClick`
  - `primary_image` (product service attribute)

## CSS and styled-components

Please AVOID CSS and SASS at all costs, prefer MUI-styled component over any other style implementation if possible.
You are encouraged to remove and migrate legacy CSS/SASS styling to MUI styled-components whenever you work throughout the codebase.

```js
// option 1
const Wrapper = styled(Box)(({ theme }) => ({
  position: 'fixed',
  top: theme.spacing(14),
  right: 0,
}))
// option 2
const Wrapper = styled(Box)`
  position: fixed;
  top: ${({ theme }) => theme.spacing(14)};
  right: 0;
`
```

## Clean Code

- No **DRY** (Don't Repeat Yourself) violations. Create/Use utility files to avoid duplicate code.

- Use meaningful and pronounceable variable names.

- Always document helper functions and components with **JsDocs** or **Typescript types**.

- Apply [separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns) in order to have smaller files, components, and functions as much as you can.

- Divide and conquer, Functions and Hooks that are longer than the screen (65+ lines) should be refactored into smaller units.

- Only include one React component per file.

- Commented out code should be deleted, not committed.

- Write [Pure Functions](https://en.wikipedia.org/wiki/Pure_function) as much as possible.

- Avoid `for` and `while` loops, use `Array.map`, `Array.forEach`, and recursive functions instead.

- Prefer small, composable, and reusable functions over bigger one-off functions.

- Treat variables and data types as if they were [immutable](https://www.freecodecamp.org/news/javascript-immutability-frozen-objects-with-examples/), as much as possible.

## Use New JavaScript Features

- Always prefer destructuring.

- Only use `const`, you could use `let` if you really need to.

- Prefer arrow functions.

- Use an optional chain operator instead of an explicit null check.

- Use the spread operator.

## Component Architecture

- When writing a simple component, create one file whose name references the component.

- When writing complex components, use the following file structure:

```js
/MyComponent
  index.js
  MyComponent.jsx
  MyComponent.test.js
  hooks.js
  ChildComponent.jsx
```

```js
// index.js
import MyComponent from './MyComponent.js'

export * from './hooks.js'
export default MyComponent
```

- Always write functional components, You are encouraged to refactor legacy class components as much as you can.

## Best Practices

React is very unopinionated about how things should be structured. This is exactly why it’s our responsibility to keep our projects clean and maintainable.

### 1. Use Ternary Operators:

Bad:

```js
const { role } = user
if (role === ADMIN) {
  return <AdminUser />
} else {
  return <NormalUser />
}
```

Good:

```js
const { role } = user
return role === ADMIN ? <AdminUser /> : <NormalUser />
```

### 2. Use object literals in order to make our code more readable:

Bad:

```js
const { role } = user
switch (role) {
  case ADMIN:
    return <AdminUser />
  case EMPLOYEE:
    return <EmployeeUser />
  case USER:
    return <NormalUser />
}
```

Good:

```js
const { role } = user
const components = {
  ADMIN: AdminUser,
  EMPLOYEE: EmployeeUser,
  USER: NormalUser,
}
const Component = components[role]
return <Componenent />
```

### 3. Don’t define a function inside render. Try to keep the logic inside render to an absolute minimum:

Bad:

```js
return <button onClick={() => dispatch(ACTION_TO_SEND_DATA)}>This is a bad example</button>
```

Good:

```js
const submitData = () => dispatch(ACTION_TO_SEND_DATA)

return <button onClick={submitData}>This is a good example</button>
```

### 4. Import in Order, Always try to import things in a certain order. It improves code readability.

The rule of thumb is to keep the import order like this:

1. Built-in (ex: React, Gatsby)

2. External (ex: Mui, Styled-components, react-query…)

3. Internal (business logic, helpers, components)

Bad:

```js
import React from 'react'
import ErrorImg from '../../assets/images/error.png'
import styled from 'styled-components/native'
import colors from '../../styles/colors'
import { PropTypes } from 'prop-types'
```

Good:

```js
import React from 'react'

import { PropTypes } from 'prop-types'
import styled from 'styled-components/native'

import ErrorImg from '../../assets/images/error.png'
import colors from '../../styles/colors'
```
