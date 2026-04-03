tranghongson@gmail.com

MERN stack - Shopping Online

Lab 10

Contents
1 MERN stack 2
1.1 Deployment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.1.1 Replit hosting . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.1.2 Configure project . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.1.3 Deploy project . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2

1
tranghongson@gmail.com
1 MERN stack
1.1 Deployment
1.1.1 Replit hosting
- Sign up an account from: https://replit.com/signup
- Create a new Repl:
  • Template: Node.js
  • Title: <repl name>

1.1.2 Configure project
- Update `server/package.json` file
```json
{
  ... ,
  "scripts": {
    "start": "node index.js"
  },
  ...
}
```
- Update `server/index.js` file
```js
// deployment
const path = require('path');
// '/admin' serve the files at client-admin/build/* as static files
app.use('/admin', express.static(path.resolve(__dirname, '../client-admin/build')));
app.get('/admin/*', (req, res) => {
  res.sendFile(path.resolve(__dirname, '../client-admin/build', 'index.html'));
});
// '/' serve the files at client-customer/build/* as static files
app.use('/', express.static(path.resolve(__dirname, '../client-customer/build')));
app.get('*', (req, res) => {
  res.sendFile(path.resolve(__dirname, '../client-customer/build', 'index.html'));
});
```
- Delete `node_modules` folder on all projects before upload.

1.1.3 Deploy project
- In Replit File tab: upload `server`, `client-admin`, `client-customer` folders.
- In shell (Replit console) run:
```bash
# in client-admin
npm install
npm run build

# in client-customer
npm install
npm run build

# in server
npm install
npm start
```
- Webview: https://<repl name>.repl.co

2
tranghongson@gmail.com
3
