## Genkit App — Recipe Generator

This project demonstrates a simple structured-generation flow using Genkit with the Google GenAI plugin to create recipes from a main ingredient and optional dietary restrictions. The flow returns strongly-typed JSON (title, description, times, servings, ingredients, instructions, tips).

### Tech Stack
- **Genkit** with **@genkit-ai/google-genai**
- **TypeScript** (run via `npx tsx`)
- **dotenv** for environment variables

### Project Structure
- `src/index.ts`: Defines and runs `recipeGeneratorFlow` using Gemini 2.5 Flash and Zod schemas.
- `package.json`: Root project scripts and dependencies.
- `genkit-test/`: Minimal secondary package for local experiments (optional).

### Prerequisites
- Node.js 18+ and npm
- A Google AI Studio API key with access to Gemini models

### Setup
1. Install dependencies at the repo root:
   ```bash
   npm install
   ```
   If you plan to use `genkit-test/` as well:
   ```bash
   cd genkit-test && npm install && cd ..
   ```

2. Create a `.env` file in the repo root and add your API key:
   ```bash
   echo "GOOGLE_API_KEY=your_api_key_here" > .env
   ```
   The app loads environment variables via `dotenv` at startup.

### Running
- Dev mode with the Genkit UI (recommended):
  ```bash
  npm run genkit:ui
  ```
  This starts Genkit and watches `src/index.ts`. The terminal will display a local UI URL you can open to inspect flows and runs.

- Directly run the flow without the UI:
  ```bash
  npx tsx src/index.ts
  ```

### What It Does
`src/index.ts` defines a `recipeGeneratorFlow` with a typed input and output schema. The sample `main()` invocation generates an avocado vegetarian recipe and logs the structured result to the console.

Example input (inside `main()`):
```ts
await recipeGeneratorFlow({
  ingredient: 'avocado',
  dietaryRestrictions: 'vegetarian',
});
```

Expected output shape (example fields):
```json
{
  "title": "...",
  "description": "...",
  "prepTime": "...",
  "cookTime": "...",
  "servings": 4,
  "ingredients": ["..."],
  "instructions": ["..."],
  "tips": ["..."]
}
```

### Customizing
- Change the target model or parameters in `src/index.ts` where `googleAI.model('gemini-2.5-flash', { temperature: 0.8 })` is set.
- Adjust the input/output Zod schemas to fit your use case.
- Modify the prompt in the flow body to influence style or constraints.

### Troubleshooting
- Missing or invalid API key: ensure `.env` contains `GOOGLE_API_KEY` and you’ve restarted the process.
- Node version issues: use Node 18+.
- ESM/CommonJS import warnings: execution uses `npx tsx`, which handles TS/ESM seamlessly at runtime.

### License
ISC (see `package.json`).


