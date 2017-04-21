## New WP Engine Install
Before getting started with Git Push integration, make sure you have done the following:

1. Reset WordPress login credentials
2. Built Staging environment
3. Created SFTP credentials for Live & Staging environments
4. Logged credentials in Asana

## Git Push Integration
1. Within new install, navigate to **Git Push** in left hand nav
2. Grab SSH key in terminal:
`$ pbcopy < ~/.ssh/id_rsa.pub`
3. Add username & SSH key to provided fields & click "Add Developer"

You should be connected in 10 minutes. Following command confirms connectivity : 
    `$ ssh git@git.wpengine.com info`

### Add Staging & Production Environments
    `
    $ git remote add production git@git.wpengine.com:production/sitename.git
    $ git remote add staging git@git.wpengine.com:staging/sitename.git
    `
If you accidentally screw up a Git remote URL, you can remove the remote and start again:
    `
    $ git remote rm production
    `
