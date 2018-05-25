# Travis CI deployment to Github
All commits to branch 'master' are automatically built and tested by Travis. If you want to mark a commit as ready for release, call:  
_"git tag nameoftag" _ 
where nameoftag contains 'rel' and today's date. Then, to push the tag,  
_'git push origin master --tags' _ 
In order to include the tag in your push. No release will be deployed until a push is made with the --tags option.

# Getting the newest release
This command will wget info about the latest release, use jq to extract a download url for the .war file, then wget that:  
_"wget $(wget -qO- https://api.github.com/repos/DatabaseGroup9/ProjectGutenberg_G9/releases/latest | jq -r '.assets[] | select(.name | endswith(".war")) .browser_download_url')"  _

# Automatically replace running webapp with newest
_/opt/tomcat/temp/getNewest.sh_ downloads the newest release and replaces the current 'group9' app.