App Link: https://cmput404w20t05.herokuapp.com/ 

Superuser:
```
username: cmput404w20t05@gmail.com
password: demo
```
Github branch: `heroku-v1.1` 

## Setting up the Heroku CLI
Sign up for a free Heroku account at https://signup.heroku.com/.

Download and install the Heroku CLI tools.

```bash
wget https://cli-assets.heroku.com/heroku-linux-x64.tar.gz
tar -xvf heroku-linux-x64.tar.gz
export PATH="$PATH:$HOME/heroku/bin"
```
Ensure the heroku tool works, login to your account.

``` bash
heroku --version
# heroku/7.19.4 linux-x64 node-v11.3.0
heroku login
```

## Make connection between local and heroku app git:
``` bash
heroku git:remote -a cmput404w20t05
```

## How to make changes:
``` bash
git add <yourfiles>
git commit -m "make it better"
git push heroku heroku-v1.1:master
```

<br>
<br>
<a href="https://uofa-cmput404.github.io/lab-6-heroku.html">
reference: https://uofa-cmput404.github.io/lab-6-heroku.html
</a>
