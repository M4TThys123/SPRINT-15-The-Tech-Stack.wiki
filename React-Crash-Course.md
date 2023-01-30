
# Overview

- Intro to React
- Reusable Components
- Props
- Event Handlers
- React Hooks
- Routing
- API integration

# Bestpractises

- Returnen van een leeg html element

```
function App() {
  return (
    <>
      <Title />
      <Modal />
    </>
  );
}
```

- Gebruik maken van `<Modal />` ipv `<Modal></Modal>`
- Snel navigeren naar een file door `cmd` + `click` op een verwijzing naar een map.

```jsx
import "./App.css";
```

- Uitzetten van `<React.StrictMode>` in `$src/index.js`, zodat een props functie niet onnodig vaak. Als je extreme errors moet debunken kan je hem aanzetten.

```jsx
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

- Bij een onClick functie geen gebruik maken van de (), maar zo: `onClick={deleteTodo}` Anders voert hij de functie al uit
- Als je parameter wilt mee geven dan zet je een callback functie in de onClick.
    
    `onClick={() **=>** deleteTodo(1)}`
    

# Intro to React

---

React is  een JavaScript library voor het bouwen van user interfaces.

Waarom gebruiken we react

- Makkelijk om te gebruiken (goede dev experience
- onderhoudbaar
- schaalbaar voor grotere projecten met teams
- **Populairste frontend Framework**

### React opzetten

```css
npx create-react-app naam
npm start
```

Maak van de App.js een App.jsx file, dat zorgt ervoor dat je html code geformatteerd kan worden.

### Exporteren van een function

Doe je doormiddel van een export van de functie en een import met 

`$src/app.jsx`

```jsx
function App() {
  return (
    <div className="App">
      <header className="App-header">
        <h1>Mijn naam is Matthijs</h1>
      </header>
    </div>
  );
}
export default App;
```

`$src/index.js`

```jsx
import App from './App';

// StrictMode uitztten 
root.render(
    <**App** /> 
);

```

# Reusable Components

---

Waarom gebruiken we Reusable Components? → zorgt voor minder gedupliceerde code en maakt de code schooner.

## Twee delen van een component

- Maken van een component
- Gebruik maken van een component

### Maken van een component

Je maakt een map components aan en daar stop je een jsx file in.

1. **Maak een jsx bestand aan in de components map.**
    - `$src/components/Todo.jsx`
2. **In dit bestand maak je een functie aan**
    - `function Todo() { }` de Todo moet beginnen met een capital
3. **In deze functie, return je was jsx.**
    - `function Todo() {
        return <div>ToDo</div>
    }`
4. Exporteer de function
    - `export default Todo`

```jsx
function Todo() {
    return (
        <div>ToDo</div>
    )
}

export default Todo
```

### Gebruik maken van een component

`$src/app.jsx`

1. **Importeren van functie.**
    - `import Todo from './components/Todo'`
2. Gebruiken van component
    - `<Todo />` of `<Todo></Todo>`

```jsx
import './App.css';
import Todo from './components/Todo';

function App() {
  return (
    <div>
      <Todo></Todo> // Of
			<Todo />   
    </div>
  )
}

export default App;
```

# Props

---

Props helpen om componenten dynamisch te maken.  Zorgt voor controle over de data in het component.

## Twee delen van een prop

### Maken van een prop

- Stop de property name en value in het component `<Todo />`
- Als je een nummer wilt toevoegen dan zet je deze in `{ nummer }`

```jsx
<Todo propName="Prop Value"/>
<Todo propName={1}/>
```

### Gebruik maken van een prop

- Stop de props in de parameter van de functie.

```jsx
function Todo({ propName }) {
	...
}
```

- Gebruiken van props

```jsx
function Todo({ propName }) {
	Return <div>{ propName }</div>
}
```

- Wanneer je de props functie console.logt zie je dat de functie meerder keer word gecallt, dat komt door de striktmode.
- Schakel striktmode uit. Anders voert hij een functie mee keer uit dan nodig

 `$src/app.jsx`

```jsx
<Todo title="Sprint 14 afronden"/>
// Als je een ander type als een string wilt gebruiken
<Todo title={3}/>
```

`$src/components/Todo.jsx`

```jsx
function Todo(props) {
    console.log(props.title)
  return (
    <div className='todo'>
      <h2>{ props.title }</h2>
      <button>Delete</button>
    </div>
  );
} 

// Tussen curly brackets is better practice
function Todo({ title }) {
  return (
    <div className='todo'>
      <h2>{ title }</h2>
      <button>Delete</button>
    </div>
  );
}
```

## Meerdere props

- vul de property name en value in

```html
<Todo propName=”Prop Value” propTwo=”second Prop Value”/>
```

- Accepteer props als parameter

```jsx
function Todo({ propName, propTwo }){
	...
}
```

- Gebruik props

```jsx
function Todo({ propName, propTwo }){
	return <div> { propName} {propTwo } </div>
}
```

`$src/app.jsx`

```jsx
<Todo 
	title="Sprint 13 afronden"
	pargraph="Maak een squadpage"
/>
```

`$src/components/Todo.jsx`

```jsx
function Todo({ **title**, **pargraph** }) {
  return (
    <div className='todo'>
      <h2>{ **title** }</h2>
      <p>{ **pargraph** }</p>
      <button>Delete</button>
    </div>
  );
}
```

![Schermafbeelding 2022-10-25 om 17.04.18.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/95c87e3c-6da6-4c8c-b2ca-693ea97e9e3c/Schermafbeelding_2022-10-25_om_17.04.18.png)

# Event Handlers

---

Event Handlers zijn code wat uitgevoerd wanneer er een ‘event’ plaatsvind. De belangrijkste zijn:

- `onClick`
- `onChange`
- Bij een onClick functie geen gebruik maken van de (), maar zo: `onClick={deleteTodo}` Anders voert hij de functie al uit
- Als je parameter wilt mee geven dan zet je een callback functie in de onClick.
    
    `onClick={() **=>** deleteTodo(1)}`
    

## onClick

```jsx
function Todo({ title, pargraph }) {
  function deleteTodo(id) {
    console.log("deleteTodo", title, id)
    // deleteTodo Sprint 15 afronden 1
  }

  return (
    <div className='todo'>
      <h2>{ title }</h2>
      <p>{ pargraph }</p>
      <button onClick={() => deleteTodo(1)}>Delete</button>
    </div>
  );
}
```

## onChange

```jsx
<input
	type="text"
	onChange={(event) => {
	console.log(event.target.value);
	}}
/>
```

### Console.logging van cancel en confirm buttons

```jsx
function Modal({ title }) {
  function cancel() {
    console.log("cancel");
  }
  function confirm() {
    console.log("confirm");
  }
return (
    <div>
			<button className="btn btn__cancel" onClick={cancel}>
				Cancel
			</button>
			<button className="btn" onClick={confirm}>
				Confirm
			</button>
		</div>
  );
}
```

Code kan nog beter geschreven worden, omdat de de cancel en confirm een line zijn.

```jsx
return (
    <div>
			<button onClick={() => console.log('cancel')} className="btn btn__cancel">
				Cancel
			</button>
			<button onClick={() => console.log('confirm')} className="btn">
				Confirm
			</button>
		</div>
  );
```

# React Hooks

# ☠️ Heel lastig ☠️

---

Er zijn meerdere react hooks, maar dit zijn de belangrijkste:

- useState
- useEffect

## useState

Is de manier waarop we variable definiëren in React.  `useState` is super OP, omdat elke keer als de variable verandert, wordt de pagina opnieuw gerenderd.

### Conditional Rendering

Het renderen van een component wanneer een specifieke conditie wordt  geaccepteerd.

```jsx
function App() {
	let isModalOpen  = false;
	
	return (
		{isModalOpen ? <Modal title="Are you sure?" /> : null}
		{isModalOpen ? <Modal title="Are you sure?" /> : <></>}
		{isModalOpen && <Modal title="Are you sure?" />} // afkorting
	)
}
```

Zolang de `isModalOpen` een waarde heeft van `true` zal je hem zien en als deze `false` is. Zie je hem niet.

In react wordt een `boolean` met de waarde van `false` niet gerenderd.

## Toggle modal

```jsx
import React, { useState} from "react";

function App() {
  const [showModal, setShowModal] = useState(false) 
  
return (
    <>
      <div>
        <button onClick={() => setShowModal(true)}>Add todo</button>
      </div>
		</>
  );
}

export default App;
```

![Schermafbeelding 2022-10-25 om 22.23.23.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/d35637ea-4b33-45d1-a7ac-751593c1f1a6/Schermafbeelding_2022-10-25_om_22.23.23.png)

## Counter component

`App.jsx`

```jsx
import Counter from "./components/Counter"

function App() {
  
  return(<Counter />)
}
```

`Counter.jsx`

```jsx
/**
* 1. Create a "Coutnter.jsx" Component
* 2. Create a default `count` of 0
* 3. Create a button to incriment `count` by 1
* 4. Create a button to incriment `count` by 1
* 5. Import your Counter in App.jsx and test it
*/

import React, {useState} from "react";

function Counter() {
  const [counter, setCounter]= useState(0)
  function plusCounter() {
    setCounter(counter + 1)
    console.log(counter)

  }
  function minCounter() {
    setCounter(counter - 1)
    console.log(counter)
  }

  return (
    <div>
      <button onClick={minCounter}>-</button>
      {counter}
      <button onClick={plusCounter}>+</button>
    </div>
  );
}

export default Counter;
```

Stel je wil de counter met 2 toevoegen, dan gaat dat niet op deze wijze. Hiervoor heb je een callback functie nodig in

```jsx
// Deze code werkt niet
function minCounter() {
    setCounter(counter - 1)
    setCounter(counter - 1)
  }
```

Als de nieuwe waarde afhankelijk is van de vorige waarde, dan moet je een `callback` `functie` gebruiken. 

```jsx
const [counter, setCounter]= useState(0)

function plusCounter() {
    setCounter((vorigeCounter) => vorigeCounter + 1)
    setCounter((vorigeCounter) => vorigeCounter + 1)
  }
```

# Routing

---

# API integration