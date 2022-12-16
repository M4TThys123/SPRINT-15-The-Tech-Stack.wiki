Deze opdracht heb ik gemaakt in `React` + `Prismic.io` gekozen als mijn Tech-Stack.
Mijn onderzoek kun je vinden in de [✨Justify Your Techstack: deeltaak](https://github.com/M4TThys123/SPRINT-15-Justify-Your-Tech-Stack/wiki)

# Waarom gebruiken ik React
React is  een JavaScript library voor het bouwen van user interfaces.
- Makkelijk om te gebruiken (goede dev experience)
- onderhoudbaar
- schaalbaar voor grotere projecten met teams
- **Populairste frontend Framework**
- Veel documentatie en goede  tutorials

# Feature list


# Coding conventies
### GIT
* Goeie commit messages (gebruik hierbij ook gitmoji: https://gitmoji.dev/). 
* Bij het het oplossen van een issue deze verwijzen in de commit message.
* Documentatie schrijven in de comments op GitHub

### HTML
* Semantische HTML opstelling.
* Geen lege ALT Tags.
* Gebruik maken van Blocks, Elements and Modifiers (BEM)

### CSS
* Geen @imports gebruiken voor het inladen van fonts.

### JS
* Gebruik const als er een variable is die niet wordt veranderd.
* Gebruik alleen let waar nodig.

### Prismic.io
* Geen bevruik maken van een `-` in de benaming, dat zorgt ervoor dat het renderen van de API data niet lukt.


# Bestpractises voor React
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

[🎨 Ontwerpen](https://github.com/M4TThys123/SPRINT-15-The-Tech-Stack/wiki/%F0%9F%8E%A8-Ontwerpen)