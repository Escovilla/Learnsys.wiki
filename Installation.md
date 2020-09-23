# Installation
## Prerequisites
- git
- yarn/node

## Setting up Google Firebase for local development
1. Login to Google Firebase (link here)
2. Create a project
3. Create an application
4. Under Authentication
   - Under sign-in providers
     - enable Email/password
5. Set up Cloud Firebase
   - Create cloud Firebase
   - copy code
```
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if true;
    }
  }
}
```

## Setting up Firebase keys
1. Inside your Created Firebase project
   - select settings on the left side dashboard
     - select project settings
   - scroll down until you see "Your apps"
   - Select app
   - copy the similar file like this
   ```
   apiKey: "samplekey13213213213",
   authDomain: "sample.firebaseapp.com",
   databaseURL: "https://sample.firebaseio.com",
   projectId: "learnsys-sample",
   ```
2. install dotenv in your local repo
```
yarn add dotenv
```
3. Create `.env` file and input the code you copied from step 1
```
REACT_APP_KEY = "samplekey13213213213"
REACT_APP_DOMAIN = "sample.firebaseapp.com"
REACT_APP_URL = "https://sample.firebaseio.com"
REACT_APP_ID = "llearnsys-sample"
```

## Running
1. Fork [Learnsys](https://github.com/nicoEXE/Learnsys) 
2. Clone forked repo
3. `cd` cloned forked repo
4. Then type:
```
yarn start
```




