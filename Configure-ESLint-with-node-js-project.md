## Eslint configuration 

![Alt Text](https://s.gravatar.com/avatar/7fd8005cf64d65b427d15f61f6dc9b23?s=50&d=retro) 
# ESLint

Setp 1: Install Eslint on root of your project directory using below command - For more info [Visit Here](https://www.npmjs.com/package/eslint)
```     
        $ npm install eslint --save-dev

```
Step 2: Setup a configuration file using below command -

```
        $ ./node_modules/.bin/eslint --init

        Above Command will generate the .eslintrc json file in this file write the rules for code quality check
```

Step 3: Paste the below code to the .eslintrc file -
 ```       
             {
  "parserOptions": {
    "ecmaVersion": 8
  },
  "extends": [
    "airbnb/base"
  ],
  "env": {
    "mocha": true
  },
  "globals": {
    "expect": true
  },
  "rules": {
    "import/no-extraneous-dependencies": ["error", {"devDependencies": true}]
  }
}

```
Step 4: Now install eslint-config-airbnb-base and eslint-config-airbnb using below command for more info [Visit Here](https://www.npmjs.com/package/eslint-config-airbnb-base) 

```
     npm install eslint-config-airbnb --save-dev
     npx install-peerdeps --dev eslint-config-airbnb-base  
      
      It requires npm 5+
```

Step 5: Now go to your Webstorm IDE/Or another IDE "Settings" you are using for development and search the plugin 
        Eslint and enable it.
        
## ***************** Congratulation Eslint Configured *****************