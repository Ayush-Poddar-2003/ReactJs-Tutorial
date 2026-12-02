## What is a Controlled Component?
A Controlled Component is an input element whose value is controlled by React state.

```ts
import { useState } from 'react';

function App() {

  const [name, setName] = useState('');

  return (
    <div>
      <input
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Enter your name"
      />

      <h2>Hello, {name}</h2>
    </div>
  );
}

export default App;

// value={name},	Gets the value from React state
// onChange,     	Detects changes in the input
// e.target.value,	Gets the latest input value
// setName(),    	Updates React state
```
---

## What is an Uncontrolled Component?

An Uncontrolled Component is an input whose value is managed primarily by the DOM itself rather than React state.

React doesn't need to track every keystroke.

To retrieve its value, we commonly use useRef().

```ts
import { useRef } from 'react';

function App() {

  const nameRef = useRef(null);

  function handleSubmit() {
    alert(nameRef.current.value);
  }

  return (
    <div>
      <input
        type="text"
        ref={nameRef}
        placeholder="Enter your name"
      />

      <button onClick={handleSubmit}>
        Submit
      </button>
    </div>
  );
}

export default App;

// useRef(null),     creates a reference.
// ref={nameRef},    connects that reference to the input element.
// nameRef.current,  gives access to the actual DOM element.
// nameRef.current.value,  retrieves its current value.

// We read the value when the user clicks Submit.
```