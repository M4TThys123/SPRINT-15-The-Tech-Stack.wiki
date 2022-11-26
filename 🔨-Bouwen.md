
# Components
Waarom gebruiken we Reusable Components? → zorgt voor minder gedupliceerde code en maakt de code schooner.

## Twee delen van een component
- Maken van een component
- Gebruik maken van een component

# Props
Props helpen om componenten dynamisch te maken.  Zorgt voor controle over de data in het component.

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

[⚙️ Integreren](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/wiki/%E2%9A%99%EF%B8%8F-Integreren)