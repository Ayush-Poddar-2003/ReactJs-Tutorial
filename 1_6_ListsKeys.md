What are Lists in React?
In React, lists are used to display multiple similar elements dynamically.

```ts
function App() {
  const employees = [
    "Ayush",
    "Rahul",
    "Amit",
    "Priya"
  ];

  return (
    <div>
      <h1>Employee List</h1>

      <ul>
        {employees.map(employee => (
          <li>{employee}</li>
        ))}
      </ul>
    </div>
  );
}

export default App;
```

## What are Keys in React?
You might have noticed something missing in the previous example.  
React expects a unique key prop when rendering elements from a list.  
> A key is a special attribute that helps React identify which list items have been added, removed, or changed.

```ts
function App() {
  const employees = [
    "Ayush",
    "Rahul",
    "Amit",
    "Priya"
  ];

  return (
    <ul>
      {employees.map((employee, index) => (
        <li key={index}>
          {employee}
        </li>
      ))}
    </ul>
  );
}
```

However, using the array index as a key is not always recommended.

----

The recommended approach is to use stable, unique identifiers.

```ts
function App() {
  const employees = [
    { id: 101, name: "Ayush", role: "SDE" },
    { id: 102, name: "Rahul", role: "Developer" },
    { id: 103, name: "Amit", role: "Designer" }
  ];

  return (
    <div>
      {employees.map(employee => (
        <div key={employee.id}>
          <h3>{employee.name}</h3>
          <p>{employee.role}</p>
        </div>
      ))}
    </div>
  );
}

export default App;
```

### Filtering

```ts
function App() {
  const employees = [
    { id: 1, name: "Ayush", department: "Engineering" },
    { id: 2, name: "Rahul", department: "HR" },
    { id: 3, name: "Amit", department: "Engineering" }
  ];

  const engineeringEmployees = employees.filter(
    employee => employee.department === "Engineering"
  );

  return (
    <div>
      {engineeringEmployees.map(employee => (
        <p key={employee.id}>
          {employee.name}
        </p>
      ))}
    </div>
  );
}
```