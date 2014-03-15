
if you need  execute grunt task in heroku use:
[heroku grunt build pack](https://github.com/mbuchetics/heroku-buildpack-nodejs-grunt)

set environment:
`heroku config:set NODE_ENV=production`

if you have a Countinuos Integration server as [drone.io](http://docs.drone.io)
remember to register ssh-key: register ssh-key from [drone.io deploy](http://docs.drone.io/heroku.html)

for database register environemt URI:
`heroku config:set MONGOLAB_URI=mongodb://<dbuser>:<dbpassword>@ds061238.mongolab.com:61238/meanp-seed`