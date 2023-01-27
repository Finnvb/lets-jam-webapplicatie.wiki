Voor dit project heb ik gebruik gemaakt van React en Vite.

React is een Javascript library om gebruikersinterfaces mee te bouwen. Met behulp van componenten kun je gemakkelijk herbruikbare code gebruiken om webapplicaties mee te bouwen. Vite is een build-tool die de ervaring van front-end development aanzienlijk verbetert. Je kunt Vite gebruiken om een ​​dev server op te zetten voor frameworks als React. In tegenstelling tot 'React-app' is de dev server van vite een stuk sneller.

Voor het fetchen van data heb ik gebruik gemaakt van de API van [TheCocktailDB](https://www.thecocktaildb.com/). Met deze API kun je op verschillende manieren cocktails opzoeken. Zo kun je zoeken naar naam, eerste letter of id van een cocktail. Ook kun je filteren op categorie. 

Hieronder leg ik uit wat de code doet voor het vinden van een random cocktail.

```
const [data, setData] = useState(null);
  const [data1, setData1] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
 

  const randomize = ()=> {
    fetch(`https://www.thecocktaildb.com/api/json/v1/1/random.php`)
    .then((response) => {
      if (!response.ok) {
        throw new Error(
          `This is an HTTP error: The status is ${response.status}`
        );
      }
      return response.json();
    })
    .then((actualData) => {setData(actualData);
    console.log(actualData)})
    .catch((err) => {
      setError(err.message);
      console.log(err.message);
    });
  }

```

Ik heb een arrow function genaamd randomize waarmee ik de data fetch voor het ophalen van een random cocktail. Met fetch() stuur ik een request naar de server. Als de response een value van 'ok' heeft wordt de json teruggestuurd, zoniet wordt er een error gestuurd. Vervolgens wordt de json data in actualData variable gestopt en wordt dit gelogd naar de console.
```
     <Section id="random" title="Random drink">
        <div className="container">
          <button onClick={randomize} className="randomize">
            
            <img className="random-img"  src={randomizeImg} alt="Randomize" />
            
            <p>Randomize</p>
          </button>

          {/* <img className="loading" src={loadingCocktail} alt="loading-cocktail" /> */}
<div className="center">
         
          {data &&
          data.drinks.map(({ idDrink, strDrink, strDrinkThumb}) => (
            <a href={idDrink}>
            <div className="center" key={idDrink}>
              <img className="cocktail-image-random" key={idDrink} src={strDrinkThumb} alt={strDrink} />
              <p>{strDrink}</p>
            </div>
            </a>
          ))}
          </div>
        </div>
      </Section>

```

Ik heb een component genaamd Section. Deze component heeft als prop titel met de waarde 'random drink'. Zodra je op de button klikt wordt de randomize function aangeroepen en worden de waardes van idDrink, strDrink en strDrinkThumb veranderd.

## ChatGPT

Omdat ik vond dat er een inleidende tekts miste op de website heb ik gebruik gemaakt van ChatGPT. ChatGPT heeft voor mij een paragraaf geschreven over cocktails. ChatGPT is de grootste ontwikkeling op dit moment omtrent AI technologie. Met ChatGPT kun je zoektermen invullen zoals: een heerlijke kookrecept met aardappelen, hoe animeer ik een SVG of schrijf een paragraaf over cocktails. Het resultaat hiervan heb ik gekopieerd en gebruikt in mijn project.

![afbeelding](https://user-images.githubusercontent.com/26089533/215153844-d99af214-c130-4ec9-8f99-bbc9fdd39a93.png)
 