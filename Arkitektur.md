## Systemdesign

Appen är uppbyggd i Node.js enligt klassisk MVC-arkitektur där Express hanterar HTTP-routes via (en, i mitt fall) controller, logiken sköts i Model-lagret (som i mitt fall är utility-mappen i huvudsak) och vyerna renderas med EJS (Views). Allt sker med server side rendering (SSR) och klienten presenteras med färdig HTML som stylats med TailwindCSS och ett animeringsbibliotek.

Allt körs i Docker Compose-containrar (Node.js/Express), vilket gör utveckling, testning och deployment reproducerbart. I GitLab CI/CD körs build och tester automatiskt vid varje push.

Ur ett säkerhetsperspektiv används biblioteket `helmet` med undantag för animejs & Arlas bildbank. Då det inte lagras personuppgifter anser jag att detta är tillräckligt.

Det saknas en central felhantering som bör implementeras i samband med nya features framöver. Kandidat för #Roadmap i README:n.

## Detta är ett simpelt sekvensdiagram i mermaid som i stort visar hur flödet ser ut när en veckosedel genereras och presenteras för klienten.

```mermaid
sequenceDiagram
    Client->>RecipeController: Clicks "Ge mig recepten!"
    RecipeController->>recipeService: getRecipes(... params)
    recipeService-->>RecipeController: Return formatted recipes
    RecipeController->>RecipeController: Inject recipes into a EJS-file
    RecipeController->>Client: Render freshly updated EJS-view with recipes to Client
```