FAQ

1) How do you debug React Native code while the app is running in the simulator?
Answer: `Cmd+D from within the Simulator. It'll popup Chrome and from there you can use the Developer Tools.`

2) Is there dropdown menu functionality? 
Answer: Yes Picker component

3) ReactNative on Rails setup (haven't tested yet):

  * a. `rails new <ProjectName>`
  * b. `cd <ProjectName>`
  * c. `create-react-native-app frontend`
  * d. Move all non-`.js` files one level, into the <ProjectName> folder
  * e. `cmd + t` for `crna-entry.js`
  * f. In this file, `cmd + f` for `_App`. Change the line to
 
```js
var _App = require('../../../../frontend/App');
```

  * g. `npm start`. Hopefully this works.