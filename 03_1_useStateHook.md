# HOOKS
Introduced after React 16.8.  
Older react used class-based components but now functional are used.  

To achieve state, lifecycle, other features of class componenents in functional components, we use hooks.

Popular Hooks :- 

1. useState
2. useEffect
3. useContext
4. useRef
5. useReducer

---
### Common stuff -
1. Starts with `useHookname`
2. Always used with functional component
3. Always on top, not inside any (if, sub block, brackets)

----

`const [state, setState] = useState(initialValue);`

```ts
import { useState } from 'react';

function App() {

  const [count, setCount] = useState(0);

  function increaseCount() {
    setCount(count + 1);
  }

  function decreaseCount() {
    setCount(count - 1);
  }

  return (
    <div>
      <h1>Counter: {count}</h1>

      <button onClick={increaseCount}>
        Increase
      </button>

      <button onClick={decreaseCount}>
        Decrease
      </button>
    </div>
  );
}

export default App;
```

---

Lazy initialization
Suppose calculating the initial state is expensive.

`const [data, setData] = useState(expensiveCalculation());`

`const [data, setData] = useState(() => expensiveCalculation());`

React calls this initializer function to calculate the initial state rather than evaluating the calculation on every render.

----

## Object Updation Spread

```ts
import { useState } from 'react';

function Employee() {

  const [employee, setEmployee] = useState({
    name: 'Ayush',
    age: 23,
    department: 'Engineering'
  });

  function changeDepartment() {
    setEmployee(prev => ({
      ...prev,
      department: 'Marketing'
    }));
  }

  function increaseAge() {
    setEmployee(prev => ({
      ...prev,
      age: prev.age + 1
    }));
  }

  return (
    <div>
      <h2>{employee.name}</h2>
      <p>Age: {employee.age}</p>
      <p>Department: {employee.department}</p>

      <button onClick={changeDepartment}>
        Change Department
      </button>

      <button onClick={increaseAge}>
        Increase Age
      </button>
    </div>
  );
}

export default Employee;
```

```ts
// Updating a normal property
setEmployee(prev => ({
  ...prev,
  name: 'Rahul'
}));

// Updating a nested property
setEmployee(prev => ({
  ...prev,
  address: {
    ...prev.address,
    city: 'Gurugram'
  }
}));
```

## Adding elements to an array
```ts
setEmployees([
  ...employees,
  'Priya'
]);
```

## Removing element
```ts
setEmployees(prev =>
  prev.filter(employee => employee !== 'Rahul')
);
```

## Updating element
```ts
setEmployees(prev =>
  prev.map(employee =>
    employee.id === 2
      ? { ...employee, salary: 60000 }
      : employee
  )
);
```