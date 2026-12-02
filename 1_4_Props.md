# <center>PROPS 
(short for Properties)  
To transfer data from one component to other.

```jsx
//App.jsx

function App(){
  return(
      <User name="Ayush Poddar" age={22} /> 
      //props send while attaching
  )
}
export default App
```

```jsx
// User.jsx

function User(param) { 
    return (
        <>
            <h1>{param.name}</h1> //both which were sent above
            <h1>{param.age}</h1>
        </>
    )
}

//OR Props with Destructuring
function User( {name, age} ) { //Directly, destructuring
    return (
        <>
            <h1>{name}</h1>
            <h1>{age}</h1>
        </>
    )
}
```

## <center> SENDING MULTIPLE VALUES
```jsx
const App = () => {

  let userObject = {
    name:"Ayush Poddar",
    age: 22,
    email : "ayush@gmail.com"
  }

  return (
    <>
      <User employee={userObject}/>
    </>
  )
}
```
```js
const User = ({employee}) => {
  return (
    <div>
        <h1>{employee.name}</h1>
        <h1>{employee.age}</h1>
        <h1>{employee.email}</h1>
    </div>
  )
}
```
![alt text](image-24.png)

## <center> DEFAULT PROPS
```jsx
//DEFAULT PARAMETER
function User( {name="Ayush"} ){
    return (
            <h1>Hii {name}</h1>
    )
}
```

---

## The Special children Prop
It represents the content placed between a component's opening and closing tags.

```ts
function Card({ children }) {
  return (
    <div className="card">
      {children}
    </div>
  );
}

function App() {
  return (
    <Card>
      <h2>Employee Details</h2>
      <p>Name: Ayush</p>
      <p>Role: Software Engineer</p>
    </Card>
  );
}

// Card is a reusable wrapper component.
// Everything inside <Card>...</Card> becomes its children.
// {children} renders that content inside the Card component.
```

