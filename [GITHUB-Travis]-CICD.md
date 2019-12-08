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
