## Installation

The easiest way to deploy Leanlabs Kanban board is to use docker-compose: 
assuming you have installed [docker-compose](https://docs.docker.com/compose/) and [Docker](https://www.docker.com/).

### 1. Simple usage

> git clone https://github.com/leanlabsio/kanban.git
>
> cd kanban

Change default environment variables defined in docker-compose.yml 

**Where**

Main variables

> GITLAB_HOST - Your Gitlab installation host, required
>
> KANBAN_SECRET_KEY - Your Random secret key, used to generate jwt token, required
>
> GITLAB_API_TOKEN - Your Gitlab private API token, Using for gitlab api request for all users

**Then**

> docker-compose up -d

### 2. Register App For GitLab OAuth

Go to https://gitlab.com/profile/applications or use your installed gitlab and create a new application to use OAuth authorization.

**Where**

> Redirect url http://{your-kanban-installation-host}/assets/html/user/views/oauth.html

### 3. Configure OAuth Environment

Change default environment variables defined in docker-compose.yml 

> GITLAB_OAUTH_CLIENT_ID - Application ID
> 
> GITLAB_OAUTH_CLIENT_SECRET - Application Secret 

### 4. Upgrading Kanban.leanlabs

For upgrading Kanban LeanLabs to the last version

> docker-compose pull
>
> docker-compose up -d

### 5. Basic Auth

If your gitlab installation is secured with basic authentication

> GITLAB_BASIC_LOGIN - HTTP basic authentication login
>
> GITLAB_BASIC_PASSWORD -  HTTP basic authentication password