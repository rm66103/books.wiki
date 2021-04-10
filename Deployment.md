# Deployment

## Overview
git branch `main` gets deployed to `production` on Heroku.

## Initial Setup 
In a console
```
git remote -v 

origin	git@github.com:mcm66103/books.git (fetch)
origin	git@github.com:mcm66103/books.git (push)
production	https://git.heroku.com/bookshare-prod.git (fetch)
production	https://git.heroku.com/bookshare-prod.git (push)
```

You want to see the `production` remote. 

If it does not exist for your project, then run the following commands

```
git remote add production https://git.heroku.com/bookshare-prod.git
```

## Heroku 
In order to use google cloud platform API's we must configure heroku with the following buildpack.

[heroku google application credentials buildpack](https://github.com/gerywahyunugraha/heroku-google-application-credentials-buildpack)

We do not want to store our google credentials json file in the github repo. This buildpack creates the json file during build based on the data you supply to the following environment variables. 

```
GOOGLE_CREDENTIALS=                # json data from google_credentials.json
GOOGLE_APPLICATION_CREDENTIALS=    # file name (google-credentials.json)
```

## Deploy
```
git push production main
```