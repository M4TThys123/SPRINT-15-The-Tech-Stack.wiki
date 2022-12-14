## 🛑 Create a React App [#1](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/issues/1)
### React opzetten
```bash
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

# Components
Waarom gebruiken we Reusable Components? → zorgt voor minder gedupliceerde code en maakt de code schooner.

## Twee delen van een component
- Maken van een component
- Gebruik maken van een component

## 🛑 Create a component [#2](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/issues/2)
### Maken van een component
Je maakt een map components aan en daar stop je een jsx file in.

1. **Maak een jsx bestand aan in de components map.**
    - `$src/components/Nav.jsx`
2. **In dit bestand maak je een functie aan**
    - `function Nav() { }` de nav moet beginnen met een capital
3. **In deze functie, return je was jsx.**
    - `function Nav() {
        return <div>Nav</div>
    }`
4. Exporteer de function
    - `export default Nav`

```jsx
function Nav() {
    return (
        <div>Nav</div>
    )
}

export default Nav
```
## 🛑 Use a component [#3](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/issues/3)
### Gebruik maken van een component
`$src/app.jsx`
1. **Importeren van functie.**
    - `import Todo from './components/Todo'`
2. Gebruiken van component
    - `<Todo />` of `<Todo></Todo>`
```jsx
import './App.css';
import Nav from './components/Nav';

function App() {
  return (
    <>
      <Nav />
    </>
  );
}

export default App;
```
## 🛑 Create a stylesheet (`App.css`) [#4](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/issues/4) 
- [x] Added old styling from [Sprint 14](https://github.com/M4TThys123/SPRINT-14-The-Client-Case/blob/main/static/style.css)
![Schermafbeelding 2022-11-26 om 13 50 28](https://user-images.githubusercontent.com/70703948/204089829-4cb7d2c9-6faf-46f4-9dfb-ff24597fdf55.png)

## Classes
Wanneer je een class wilt geven in een `.jsx` file. Dan gebruik je 
`className="div"` i.p.v.  `class="div"`
```jsx
function App() {
  return (
   <div className="div"> </div>
  );
}
```

## 🛑 Create a dynamic modal [#5](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/issues/5) 
### Maken van een component
Ik heb een `Modal.jsx` gemaakt in de components folder, daarnaast heb ik de styling in een apart css bestand gezet `Modal.css`.

```jsx
import './Modal.css'

function Modal() {
  return (
    <div>
      <div className="modal">
        <p className="modal__title">Weet je het zeker?</p>
        <div className="modal__buttons">
          <button className="btn btn__cancel">Annuleren</button>
          <button className="btn btn__primary">Bevestigen</button>
        </div>
      </div>
      <div className="backdrop" />
    </div>
  );
}
export default Modal;
```

### Gebruiken van de component
```jsx
import Modal from './components/Modal';

function App() {
  return (
    <>
      <Modal />
    </>
  );
}
```
![Schermafbeelding 2022-11-26 om 14 06 55](https://user-images.githubusercontent.com/70703948/204090512-64a3091a-219b-441b-843a-79dd840a43cc.png)

![Schermafbeelding 2022-12-04 om 17 05 44](https://user-images.githubusercontent.com/70703948/205501823-b1328e9b-6a80-4644-a2a1-129ac59c3635.png)

### Prop toegevoegd aan het model
`App.jsx`
```jsx
function App() {
  return (
    <>
      <Modal title="Weet je het zeker?"/>
    </>
  );
}
```

`Modal.jsx`
```jsx
function Modal({title}) {
  return (
        <p className="modal__title">{title}</p>
   )
}
```



# Props
Props helpen om componenten dynamisch te maken.  Zorgt voor controle over de data in het component.

## 🛑 Creating props [#6](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/issues/6) 
### Maken van een prop

- Stop de property name en value in het component `<Todo />`
- Als je een nummer wilt toevoegen dan zet je deze in `{ nummer }`

```jsx
<Todo propName="Prop Value"/>
<Todo propName={1}/>
```
## 🛑 Using props [#8](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/issues/8) 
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
![props](https://user-images.githubusercontent.com/70703948/204093311-e60a060b-e810-4bd9-ba5b-42c67b9c72b3.png)

## 🛑 Make `Event Handlers` [#9](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/issues/9) 
## onClick
```jsx
          <button
            className="btn btn__cancel"
            onClick={() => {
              console.log("Annuleren");
            }}
          >Annuleren</button>

          <button
            className="btn btn__primary"
            onClick={() => {
              console.log("Bevestigen");
            }}
          >Bevestigen</button>
```
Met deze code console log ik de 2 knoppen.

![Schermafbeelding 2022-11-27 om 21 06 16](https://user-images.githubusercontent.com/70703948/204157365-1f16a211-83f2-4990-aea8-7cf8dddacaaa.png)
Hier zie je dat in de terminal

## Best practice
```jsx
<button onClick={() => setShowModal(true)}>
```
Het is erg semantisch om een callback functie in een onclick event handler te schrijven, daarom is het beter om deze functie apart te schrijven en 

## 🛑 React hooks [#10](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/issues/10) 
## useState
Is de manier waarop we variable definiëren in React.  `useState` is super OP, omdat elke keer als de variable verandert, wordt de pagina opnieuw gerenderd.

## Conditional rendering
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
<img width="820" alt="Schermafbeelding 2022-11-30 om 13 30 44" src="https://user-images.githubusercontent.com/70703948/204796946-0dc02498-1eb1-4858-a418-5809975f3fb6.png">

## 🛑 Routing in React [#11](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/issues/11) 
Staat nog op de backlog

## 🛑 Set up Prismic [#12](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/issues/12) 
### Install Prismic packages
```bash
npm install @prismicio/react @prismicio/client
```
* `@prismicio/react`  helpt bij het weergeven van inhoud van Prismic.
* `@prismicio/client` helpt bij het ophalen van inhoud van de Prismic API.

### Create an API client
Een Prismic API-client is een object dat methoden bevat voor het opvragen van de Prismic API.

Maak een `prismic.js` file aan in de map `/src` zodat je componenten toegang hebben.

`/src/prismic.js`
```javascript
import * as prismic from '@prismicio/client'

// Fill in your repository name
export const repositoryName = 'your-repo-name'

export const client = prismic.createClient(repositoryName, {
  // If your repository is private, add an access token
  accessToken: '',

  // This defines how you will structure URL paths in your project.
  // Update the types to match the Custom Types in your project, and edit
  // the paths to match the routing in your project.
  //
  // If you are not using a router in your project, you can change this
  // to an empty array or remove the option entirely.
  routes: [
    {
      type: 'homepage',
      path: '/',
    },
  ],
})
```
Je moet de volgende dingen aanpassen:
* Verander de repositoryName
* Voeg een toegangstoken toe als je die hebt.
* Werk de routes bij zodat ze overeenkomen met de aangepaste typen in uw repository. Als uw app geen router gebruikt, kunt u de optie routes helemaal weglaten.

### Register the API client
Om de API-client te gebruiken, moet je deze registreren in de app's entry point.
- In React staat dit in `/src/index.js`.
- Bij Vite staat dit in `/src/main.js`.

Zet `<PrismicProvider>` rond de `<App />` en voeg de client toe, zoals hieronder. Update het pad naar de client als u deze een andere naam heeft gegeven dan /src/prismic.js.

```javascript
import React from 'react'
import ReactDOM from 'react-dom'

import './index.css'
import App from './App'

import { PrismicProvider } from '@prismicio/react'
import { client } from './prismic'

ReactDOM.render(
  <React.StrictMode>
    <PrismicProvider client={client}>
      <App />
    </PrismicProvider>
  </React.StrictMode>,
  document.getElementById('root')
)
```
Nu uitvoeren.
```bash
npm start
```
![Schermafbeelding 2022-12-14 om 16 09 43](https://user-images.githubusercontent.com/70703948/207632873-eb124f6d-e20d-4903-8dcd-e45d019f4883.png)


## 🛑 Fetch Data [#17](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/issues/17)
### Perform a query
De Prismic-integratie biedt hooks voor query's, die automatisch gebruikmaken van de client die is geregistreerd in `<PrismicProvider>`.

```jsx
import { PrismicRichText, useFirstPrismicDocument } from '@prismicio/react'

function App() {
  const [document] = useFirstPrismicDocument()

  return (
    <div>
      {document && (
        <PrismicRichText field={document.data.example_rich_text} />
      )}
    </div>
  )
}
```

### Console loggen van data 
```jsx
import { PrismicRichText, useFirstPrismicDocument } from '@prismicio/react'

function App() {
  const [document] = useFirstPrismicDocument()
  console.log(document)
}

export default App;
```
#### DevTools
![Schermafbeelding 2022-12-13 om 17 33 15](https://user-images.githubusercontent.com/70703948/207390328-6aaa23d9-f047-4418-86c5-5520a9d9efc6.png)

![Schermafbeelding 2022-12-14 om 16 10 58](https://user-images.githubusercontent.com/70703948/207633075-fe4959ef-757a-4244-ab83-dd21d1d993c5.png)
 
## 🛑 Render Data [#18](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/issues/18) 

- [x] Render a `rich text`
- [x] Render a `image`

```jsx
import {
  PrismicRichText,
  useFirstPrismicDocument,
  PrismicImage,
} from "@prismicio/react";

function App() {
  const [document] = useFirstPrismicDocument();

  return (
    <div>
      {document && <PrismicRichText field={document.data.hompage_heading} />}

      {document && <PrismicImage field={document.data.homepage__header__img} />}
    </div>
  );
}

export default App;

```

### Render the title (`key text`)

### Render homepage__header--img (`image`)

### Render home__text (`rich text`)
```jsx
function App() {
  return (
    <div>
      {document && <PrismicRichText field={document.data.test} />}
    </div>
  );
```

### Render home__image (`image`)

#### Resultaat
![Schermafbeelding 2022-12-14 om 16 02 45](https://user-images.githubusercontent.com/70703948/207631256-4224b4bb-97ce-427f-b56f-4dea21422ee9.png)

## 🛑 Emitting Events [#16](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/issues/16) 
![Schermafbeelding 2022-12-08 om 12 39 52](https://user-images.githubusercontent.com/70703948/206437622-d79b9205-a669-4482-a052-bb0359f6852d.png)
Je wilt dat je `Parent` alle logica regelt, de `Child` componenten zijn er alleen om content de displayen.

1. In je `Parent` komt je functie
2. Je moet deze mee geven als props aan je `Child`
3. Je moet deze accepteren als prop in je `Child`
4. Moet je hem uitvoeren

![Schermafbeelding 2022-12-08 om 12 42 45](https://user-images.githubusercontent.com/70703948/206438145-fd886aee-c1cc-4b9a-abe4-f84075e642be.png)

`parent.jsx`
```jsx
function App() {
  function clickedFunction () {
    console.log('Parent wordt genotificeerd')
  }
  return(
    <EmitEvent prop={clickedFunction}/>
    )
```

`EmitEvents.jsx`
```jsx
function EmitEvent ({prop}) {
    return(
        <div>
            <h1>EmitEvent</h1>
            <button onClick={prop}>Child Button</button>
        </div>
    )
}

export default EmitEvent 
```

`Console`

![Schermafbeelding 2022-12-08 om 13 20 54](https://user-images.githubusercontent.com/70703948/206445099-5f5af8d9-6c58-4e05-a5e5-39931ec55e86.png)




[⚙️ Integreren](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/wiki/%E2%9A%99%EF%B8%8F-Integreren)