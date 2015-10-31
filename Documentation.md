First of all, before you start with using ErCox Framework, you should to know one important think about ErCox Framework.

## Important
**ErCox Framework is a template of MVC architecture logic with included minimalistic additional of functionality**

It means that ErCox Framework not cares about the environments.

* If you are using the ErCox framework on shared hosting, keep in mind that you are not allowed to customize the server. Most shared hosting servers is always up to date with the latest stable versions of  Apache, MySql, PHP, etc... It means that have a risk, your application will might not work properly after some update.

To prevent this, you can use virtual environment such as [Vagrant](https://www.vagrantup.com/) or to use your own server.

* Another important thing is that ErCox Framework use Apache by default. Of course that you can configure to works properly on NGINX server, but you should to do manually.

***

### Installation

The installation is easy, just download the master, extract to public directory and that is it.
**If you use ErCox Framework locally, You must to create virtual host for your site because the engine uses URLs to create the routes.**