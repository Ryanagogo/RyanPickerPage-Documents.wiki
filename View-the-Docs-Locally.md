# View the Docs Locally

Simple steps to run this Docusaurus site on your own machine.

## Prerequisites

- [Node.js](https://nodejs.org/) version 20 or later installed
- [Git](https://git-scm.com/) installed

## Steps

1. **Clone the repo**

   ```bash
   git clone https://github.com/Ryanagogo/RyanPickerPage-Documents.git
   cd RyanPickerPage-Documents
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start the dev server**

   ```bash
   npm start
   ```

4. **Open the site**

   Your browser should open automatically. If not, go to:
   [http://localhost:3000](http://localhost:3000)

   The dev server hot-reloads, so any doc edits show up immediately.

## Optional: preview the production build

If you want to see exactly what will be deployed (instead of the dev server):

```bash
npm run build
npm run serve
```

## Troubleshooting

If the dev server is behaving oddly (e.g. showing stale content), clear the cache and restart:

```bash
npm run clear
npm start
```
