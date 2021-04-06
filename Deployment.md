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

## Deploy
```
git remote push production main
```