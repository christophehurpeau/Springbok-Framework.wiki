
[The deployment process](https://github.com/christophehurpeau/Springbok-Webmanager/blob/master/models/Deployment.php)
------------------

<pre>
1. Preparation
1a. db process in prod environment (initialize fields and relations)
1b. If failovers : update them to the master server
2. Core deployment
3. Project deployment
3a. send env file
3b. send schema.php, job.php, cli.php
3c. Prepare js and webfolder name
3d. send db
3e. Stop project if necessary
3f. rsync
3g. db process (on the server)
3h. create symbolic links for the webfolders
3i. check rights
3j. start project (if everything is good)
4. Execute job AfterDeploy
5. Delete old cores
6. If failovers : sleep for 2 minutes then update them to their slave servers
</pre>