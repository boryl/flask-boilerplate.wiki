Copy local variables to Heroku

```heroku config:set $(cat .env | sed '/^$/d; /#[[:print:]]*$/d')````

Copy variables from Heroku to local file

```heroku config >> config.txt```