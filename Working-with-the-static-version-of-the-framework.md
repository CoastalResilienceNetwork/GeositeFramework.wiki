## Overview

In an effort to make the framework deployable to Azure, while still supporting AWS, the framework was converted to a static site. This means that instead of being served from a dynamic web server and written with a back-end, the framework, when deployed only consists of a series of HTML, JS, and CSS files. This allows for a region to be hosted from Azure Blob storage, AWS S3 static site hosting, or even IIS. 

The current back-end of the framework, written in C#/ASP.NET, will be replaced completely by pre-compiled HTML and JavaScript assets that are executed in a web browser. This removes the need for deployment on a web server such as IIS. The existing front-end code was largely unmodified in the conversion process.

Static sites are generally cheaper to host and maintain than dynamic sites since a server is not used to host the site, and there are fewer components to maintain. Static sites can be served from cloud storage services like AWS S3 and Azure Blob Storage, as well as traditional web servers like IIS.

The current back-end of the framework is fairly minimal. It does things like process translation files and validate the region.json. These features have been ported to Python scripts that are used during development and by the geosite build tool.

## Developing

The framework can be developed on Windows, Linux, or MacOS/OSX. Python 2.x and Git need to be installed on the machine.

In exchange for not having a back-end, the framework has a build process that needs to be run to generate the compiled static site files. When developing the framework, the build process is automatically run by the development server.

The following scripts are in the framework repo in the `scripts` directory, and used to develop the site.

- update.py - Installs dependencies required by the framework
- server.py - Runs a development server

When setting up a machine to work on the framework for the first time, first clone the repo (**Until the static site branch has been merged into master, check out the `feature/task-1` branch to use the static version of the framework.**). Then, run the `update.py` script to install the framework dependencies.

```bash
$ python ./scripts/update.py
INFO:root:Updating python dependencies...
...
```

Once the dependencies have been installed, run the development server.

```bash
$ python ./scripts/server.py
INFO:root:Now serving on http://localhost:54634
```

> If you have [Docker](https://www.docker.com/) installed on your system, you can use the provided Docker image for development. Just add `-d` to the above scripts, and they will be run in through Docker instead of on your local host. The advantage of using Docker is that you don't have to install the framework Python requirements on your local machine.

With the development server running, edit the files using your code editor of choice, refresh the development site in your browser, and you should see your changes.

If you want to work on a plugin, clone the plugin repo to the plugin folder of the framework. Restart the development web server and the plugin should now be included in the framework. Edit the plugin files in your code editor of choice, refresh the framework in the browser, and you should see your changes.

You can also use the build tool to setup a development environment. See the [README](https://github.com/CoastalResilienceNetwork/geosite-framework-build/tree/static-site#using-the-build-script-to-set-up-a-development-environment) for more details. Once you have the environment setup, use the development scripts as described above. 

## Deploying

The existing geosite build tool has been modified to build the static site, but the script usage has largely not changed. You can use the same commands as you did to generate installers for the C# version of the site for the static version of the site. Below is an overview of how the script behavior has changed.

**Until the static site branch has been merged into master, check out the `static-site` branch to build the static version of the framework.  Also, you have to specify the --framework-branch feature/task-1. This is because the static site is on it's own branch. Once it is merged into master, you will no longer have to specify this option to build the static version.**

The first change is that the tool will now fail if there is a configuration error with the region you are trying to build. For example, if the `region.json` for the site is not formatted correctly, you will see an error like this when running the build tool:

```bash
Failed! Check that your region.json config file is properly formatted. Expecting , delimiter: line 3 column 5 (char 27)
```

Another change to the build tool is that instead of outputting an installer, it outputs a zipfile. This zipfile contains the built static site, which is ready to be deployed to the hosting platform of your choice. The `--dev` and `--prod` arguments now set the build tool to use the `development` and `prod` branch, respectively, instead of installing a region.

The [README](https://github.com/CoastalResilienceNetwork/geosite-framework-build/blob/static-site/README.md) for the build tool contains [more details](https://github.com/CoastalResilienceNetwork/geosite-framework-build/tree/static-site#installing-a-region) for deploying a region.

Also, included in the zipfile are several `version.txt` files. These files contain the git commit sha of the deployed version of the region repo, framework repo, and plugin repos. When the is deployed, these files can be accessed online and will help confirm which versions of the framework components are deployed. The region and framework versions are contained in a single `version.txt` file, which is saved at the root of the site. It's contents look like this:

```
36f94b2
013143b
```

The first line is the sha of the framework, and the second line is the sha of the region. For each plugin, the `version.txt` file is stored in the root of the plugin folder for each plugin.