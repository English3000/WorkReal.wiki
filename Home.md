### FAQ

1) How do you debug React Native code while the app is running in the simulator?
Answer: `Cmd+D` from within the Simulator. It'll popup Chrome and from there you can use the Developer Tools.

2) _Is there dropdown menu functionality? 
Answer: Yes `Picker` component_

3) ReactNative on Rails setup __(haven't tested yet)__:

  * A)  `rails new <ProjectName>`
  * B)  `cd <ProjectName>`
  * C)  `create-react-native-app frontend`
  * D)  Move all non-`.js` files one level, into the <ProjectName> folder
  * E)  `Cmd+t` for `crna-entry.js`
  * F)  In this file, `Cmd+f` for `_App`. Change the line to
 
```js
var _App = require('../../../../frontend/App');
```

  * G)  `npm start`. Hopefully this works.
  * H)  If it doesn't, we may need to use [`concurrently`](https://www.fullstackreact.com/articles/using-create-react-app-with-a-server/#concurrently) and set a `"proxy": "http://localhost:3001/"` inside our `/frontend/package.json`. ([Second source](https://daveceddia.com/create-react-app-express-backend/) concurs.)
  * I) [ReactNative on Express](http://rationalappdev.com/api-backend-with-nodejs-express-and-mongodb-for-react-native-apps/)