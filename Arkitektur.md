### Detta är ett simpelt sekvensdiagram i mermaid som i stort visar hur flödet ser ut när en veckosedel genereras och presenteras för klienten.

```mermaid
sequenceDiagram
    Client->>RecipeController: Clicks "Ge mig recepten!"
    RecipeController->>recipeService: getRecipes(... params)
    recipeService-->>RecipeController: Return formatted recipes
    RecipeController->>RecipeController: Inject recipes into a EJS-file
    RecipeController->>Client: Render freshly updated EJS-view with recipes to Client
```