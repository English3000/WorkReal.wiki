### FAQ

1) How do you debug React Native code while the app is running in the simulator?
Answer: `Cmd+D` from within the Simulator. It'll popup Chrome and from there you can use the Developer Tools.

2) _Is there dropdown menu functionality? 
Answer: Yes `Picker` component_

3) ReactNative on Rails setup (haven't tested yet):

  * A)  `rails new <ProjectName>`
  * B)  `cd <ProjectName>`
  * C)  `create-react-native-app frontend`
  * D)  Move all non-`.js` files one level, into the <ProjectName> folder
  * E)  `Cmd + t` for `crna-entry.js`
  * F)  In this file, `cmd + f` for `_App`. Change the line to
 
```js
var _App = require('../../../../frontend/App');
```

  * G)  `npm start`. Hopefully this works.