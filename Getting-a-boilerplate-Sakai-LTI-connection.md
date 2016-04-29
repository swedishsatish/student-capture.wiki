# Introduction

This guide will show how to create a [Sakai](https://www.sakaiproject.org/) instance and to connect it to an external tool.

# Prerequisites

* Php 5
* Apache2
* Java 8

# Setting up Sakai

1. [Download Sakai](https://www.sakaiproject.org/download-sakai) (I used version 10.6 for *nix. At the time of writing, Cambro is using 10.5)
2. Extract the file
3. `cd sakai_root/ && ./start_sakai.sh`
4. Wait (between 30 seconds and 10 minutes)
5. In a browser, connect to `http://localhost:8080/portal`

# Setting up tool boilerplate

1. Download the contents of [this directory](https://github.com/sakaiproject/sakai/tree/master/basiclti/basiclti-docs/resources/docs/sakai-api-test)
2. Place the directory in `var/www` (or anywhere other directory served by apache2)
3. Make sure the tool boilerplate may be used by connecting to `http://localhost` in a browser. If no LTI tool-thing can be found, make sure that Apache2 finds and serves `index.php`. (Check user permissions and apache configuration file)

# Configuring [Sakai](https://www.sakaiproject.org/) to allow the otol

1. Log in to [Sakai](https://www.sakaiproject.org/) as an administrator (default user: admin, password: admin)
2. In the Admin workspace, choose "External Tools"
3. Choose `tools available in this system`.
4. Choose `Add lti 1.1 tool`

More info may be found [here](http://longsight.screenstepslive.com/s/sakai_help/m/29674/l/287477-how-do-i-make-an-lti-1-1-tool-available-to-site-owners)

# Adding external tool to a site/course

1. Log in to [Sakai](https://www.sakaiproject.org/) as a site/course administrator (or system administrator)
2. At the site workspace, choose "site info"
3. Add external tool
4. Choose the tool to add
5. If the tool boilerplate has been properly set up, settings can be found at `http://localhost`

# Using the tool

1. Log in to [Sakai](https://www.sakaiproject.org/) as a user allowed to access the tool-enabled site/course.
2. Choose the external tool.
3. Press "launch the tool"
4. Victory