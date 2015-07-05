We mostly follow the instructions for MySQL at http://infocenter.pentaho.com/help/index.jsp

See the section "Install with your own BA Repository"

* Prepare Environment

Setup MySql database. Create the three accounts required by Pentaho. Ensure they have the required capabilities.

I have used the password "17bananas" on all pentaho related accounts.

MySql root account password is the same as the server root password on Colossus but we may want to pick a different password on our cloud servers.

* Initialize Repository

There are three files in the pentaho/sensai directory on Colossus. These should be part of the automatic pentaho deployment. We need to source them to our mysql database, something like

pentaho% cd ~/sensai
pentaho% mysql -u root -p < *.sql
password: <mysql root password>

* Configure Repository

* Glassfish Setup Modifications

Do the "Download and Install H2 JDBC Drivers" step.
Nothing else below that step matters for us. Instead, we need to configure Glassfish in the Glassfish Admin panel and in the project panel.

* NetBeans Project settings changes

In Netbeans entry for GlassFish Server Properties, check the box for "Enable JDBC  Driver Deployment".
