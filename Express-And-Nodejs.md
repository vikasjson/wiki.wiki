##### Problem: If Nodejs API data is sending null to any AJAX request. 
```
To avoid this problem need to add 'CORS' npm module as a middleware to the express config.

Sudo Code:

npm install --save cors
const cors = require('cors');
app.use(cors());
```