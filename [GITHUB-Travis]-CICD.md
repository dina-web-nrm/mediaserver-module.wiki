# Link Github and Travis. 2019-12-08

non-enterprise 

1. github.com
2. travis-ci.org (log in with your github.com account)
- see that there is a link/sync to your project

verify the link between travis and github.
1. log in to github.com
- see your project, settings/webhooks - you should see a 'notify.travis-ci.org'

**github.com**

1. 'profile' / 'settings' / 'developer settings'
2. 'Personal access tokens'
3. 'Generate a new token' (add notes) 
4. copy the token

**travis-ci.org** 

1. https://travis-ci.org/dina-web-nrm/mediaserver-module/settings 
2. 'Environment Variables'
- Create 'HEMLIGT' and paste the 'github token' from above
3. press 'Add'

**.travis.yml** (use quotes around the variable $HEMLIGT !?)

```
language: java
jdk:
- openjdk8
script: mvn clean install
deploy:
  provider: releases
  skip_cleanup: true
  api_key:
    secure: "$HEMLIGT"
  file_glob: true
  file: ear/target/mediaserver-ear.ear
  overwrite: true
  on:
    repo: dina-web-nrm/mediaserver-module
    all_branches: true
    tags: true
```

**From your local machine**

```
$ git config --global push.followTags true
$ git tag -a v3.1.vega -m "testing "
$ git push --tags
```

**if OK, travis says** 

```
Logged in as Ingi Erli
Deploying to repo: dina-web-nrm/mediaserver-module
Current tag is: v3.1.vega
Setting target_commitish to 4a10fcab0f91732366fc3d63a530adb665caa6ee
Preparing deploy
Deploying application
Done. Your build exited with 0.
```