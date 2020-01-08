##### Problem: If Nodejs API data is sending null to any AJAX request. 
```
To avoid this problem need to add 'CORS' npm module as a middleware to the express config.

Sudo Code:

npm install --save cors
npm install --save @types/cors    // This line is required for typescript

const cors = require('cors');
app.use(cors());
```