### Sample State

```js
{
  errors: [''],

  session: {
    currentUser: {
      id: #, role_ids: [#], //reverse-chronologically
      follow_ids: [#] //other roles the user has followed
    }
  },

  work: { //fetch projects during roles AJAX request
    roles: {
      #: {
        id: #, user_id: #, title: '', location: '', start_date: _, //...other attr's
        project_ids: [#]
      }
    },
    projects: {
      #: {
        id: #, role_id: #, project: '', //...other attr's
        real_ids: [#]
      }
    },
  },

  reals: {
    all_ids: [#],
    by_id: {
      #: {
        id: #, role_id: #, project_id: #, body: #, 
        truths: #
      }
    }
  }
}
```

### FAQ

0) Resolving a Bug

* A) Check if the Expo & Rails servers are running (or kill them & restart them)
* B) Read their error messages (and those in the remote debugger)
* C) Try turning the remote debugger off (if it's open)
* D) Check whether Postgres is on
* E) Delete your repo & clone from GitHub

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