Octopus has two types of users, one system user and regular users. System user is also called the boot user which is responsible for the first login and for creating other users. You can not use octopus without a system user.

A system user can be created with using octopus console. If you configured the octopus console then you can create the system user by following these steps;

* login to the octopus console (eg. `ssh username@localhost -p 2222`)
* type su -h for the system user management command usage help.
* To create a system user you can use the following command: `su -m c -u system -p mySecretPass -e system@mydomain.com`

If you created the system user successfully then you are ready to go for creating other regular users. To create a regular user follow these steps;

* Login to the application with the system user account
* Select users menu on the sidebar navigation panel
* Press the plus button on the top left of the user table
* Fill the user information.