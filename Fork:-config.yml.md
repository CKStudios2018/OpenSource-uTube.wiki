# This section is for those making a fork.
This section goes over the importance of your config.yml file.

## Why do I need the config.yml file?
The config.yml file is very important for the site's functionality, as it has the key element `baseurl:` which contains the URL Base if hosted on a private URL. It's also important for when it's not hosted on a private domain, as GitHub will always define the base to be: `{username}.github.io/{repo-name}/`.

Essential parts depend on the base URL, therefore, the config.yml file.

## How do I set it up?
### Custom domain names
To setup custom domains with GH Pages, you need the following things:
* A domain name that you can set the IP addresses to

Now, go to [GitHub's Support pages](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site) and follow the instructions. If you need any help, my GitHub username is @ByeMC, and I'll work on making a better tutorial later


***

For the general public domain provided by GitHub, just use the name of the GH repo (so `/OpenSource-uTube`). The file is already set up, and ready for any direct forks. However, if you rename the repo, you will need to change the base URL accordingly.