## Some of the heroku command line cheat sheet are : 

#### For login : 
```
heroku login
// prompt will ask for your userid and password
```

#### To create a new project : 
```
// heroku create appName>
heroku create ongikar
```

#### To spin up the local app : 
```
heroku local
```

#### To spin up the remote app : 
```
// heroku open -a <appName>    
heroku open -a ongikar
```

#### To run bash command : 
```
// first login to bash
heroku run bash -a ongikar
$ // run your commands
```

#### To restart the dyno :
```
// heroku ps:restart <dynoName> -a <appName>
heroku ps:restart ongikar -a ongikar
```

#### To start a specific process :
```
// heroku ps:scale <processName>=<# of processes> --app <appName>
heroku ps:scale web=1 --a ongikar
```
