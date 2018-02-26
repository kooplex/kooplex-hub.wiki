# User Documentation
## Introduction
It's purpose is to give easy access to large databases, facilitate collaboration between members and groups and explore effective workflows in research.

## Kooplex Glossary
### Container
In this application, the 'container' always refers to Docker container. Docker computer program implements OS-level, lightweight virtualization (a.k.a. containerization). Therefore several containers can be run within a single server simultaneously (due to sharing of operating system kernel) and can cooperate with each other. Each container can only use the allocated resources and the mounted [volumes](#volume) which were (largely) fixed already at the container creation time and volume mounting at runtime is not possible.

### Image

### Notebook

### Project
- _Member_:
- _Repository_:
- _Scope_:
- _Template_:

### Report
- _Interactive document (Dashboard)_:
- _Static document (HTML)_:

### Spawner

### User

### Volume
- _Module volume_:
- _Storage volume_:

## General guidelines
### Navigation bar
Navigation bar contains the following menus:
[[https://raw.githubusercontent.com/wiki/kooplex/kooplex-hub/figs/kooplex_navbar.png|alt=kooplex_navbar]]

Only _Reports_ and _Help_ menus are available for unauthenticated users. The other menus check if a user is logged in or not. In the latter case, it redirects to login page. See details below.

### Login page
This is where credentials can be provided to log in which involve username and password. Furthermore, guest user can register and a (forgotten) password can be reset.

### Reports
This page where a user can access digested scientific output. [See details »](https://github.com/kooplex/kooplex-hub/wiki/Reports)

### Projects
This page where a user can manage jupyter notebook projects. [See details »](https://github.com/kooplex/kooplex-hub/wiki/Projects)

### Gitlab
This page where a user can browse project or file issues. See details »

### Owncloud
This page where a user can access cloud storage. See details »

### Help
This involves tutorial videos, this user documentation and contact information.