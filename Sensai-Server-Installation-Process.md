## Installing pentaho server on a CDE server

We mostly follow the instructions for installing pentaho together with MySQL at http://infocenter.pentaho.com/help/index.jsp

The above instructions are for the paid-for pentaho that comes with an installation wizard which we haven't paid for, so we have to do these thigns by hand. We also want to use MySql instead of the pentaho-supplied postgres (this shouldn't matter, and we don't get the wizard-based postgres install either).

So we ignore the wizard-based alternatives and start at the section "Install with your own BA Repository". It has subsections, discussed below in matching paragraphs.

Additional (but slightly older) install instructions for using pentaho with GlassFish is available at http://wiki.pentaho.com/display/ServerDoc1x/Pentaho+Glassfish+Deployment

If you use any information from there, please add that information to this page.

### Prepare Environment

Create linux login for user "pentaho". Setup whatever we normally do for system accounts.

Create directory ~pentaho/server and download and expand the three pentaho release files we are interested in (the version numbers may change over time):

NOTE: The instructions list the paid-for installation files - We need to **ignore** all of these: 

1. BA Server: biserver-ee-5.0.0-dist.zip.
1. Dashboard Designer Plugin: pdd-plugin-ee-5.0.0-dist.zip.
1. Geo Plugin: pentaho-geo-5.0.0-dist.zip.
1. Interactive Reporting Plugin:pir-plugin-ee-5.0.0-dist.zip.
1. Mobile Plugin: pentaho-mobile-plugin-5.0.0-dist.zip.
1. Pentaho Analyzer Pluginpaz-ee-5.0.0-dist.zip.

Instead we need the free "community" versions:

1. pentaho_solutions-1.6.0.GA.863.zip
1. pentaho_sample_data-1.6.0.GA.863.zip
1. biserver-manual-ce-5.4.0.1-130.zip

Note that "manual" here refers to "manual install" rather than any documentation. :-)

These files are available at the time this is written at:

1. Sample solutions http://downloads.sourceforge.net/pentaho/pentaho_solutions-1.6.0.GA.863.zip
1. Sample data http://downloads.sourceforge.net/pentaho/pentaho_sample_data-1.6.0.GA.863.zip
1. J2EE Deployments http://downloads.sourceforge.net/pentaho/pentaho_j2ee_deployments-1.6.0.GA.863-a.zip

The sample data zip contains the initial contents of the pentaho database.
The j2ee-deployments (biserver) is the main thing we are interested in.

Please expand these files into the **~pentaho/server** directory

### Initialize Repository

Setup MySql database. Create the three accounts required by Pentaho. Ensure they have the required capabilities:

`pentaho% mysql -u root -p`  
`password: <mysql root password>`  
 (mysql root may initially be empty but we should set it to something more secure)

Paste in the following, or make a script file for it:

`use mysql;`  
`grant all privileges on *.* to hibuser;`  
`grant all privileges on *.* to pentaho_user;`  
`grant all privileges on *.* to pentaho_admin;`  
`set password for 'hibuser'@'localhost' = PASSWORD('17bananas');`  
`set password for 'pentaho_user'@'localhost' = PASSWORD('17bananas');`  
`set password for 'pentaho_admin'@'localhost' = PASSWORD('17bananas');`  
`flush privileges;`  
`exit`  

The restriction to @'localhost' above was not done on Colossus. I don't yet know if that restriction works. If it does, then it improves security a bit so we should use the restriction unless we get in trouble.

I have used the password "17bananas" on all pentaho related accounts.

MySql root account password is the same as the server root password on Colossus but we may want to pick a different password on our cloud servers.

### Configure Repository

There are three files in the pentaho/sensai directory on Colossus. These files are slightly edited versions of the files in the just expanded data directory. These should be part of the automatic pentaho deployment. We need to source them to our mysql database, something like

`pentaho% cd ~/sensai`  
`pentaho% mysql -u root -p < *.sql`  
`password: <mysql root password>`  

On the other hand, if the pentaho release files in the data directory change then we need to edit them again to match our minbor changes (mainly removing the passwords; we set MySQL passwords when creating the accounts).

### Glassfish Setup Modifications

Do the "Download and Install H2 JDBC Drivers" step.
Nothing else below that step matters for us. Instead, we need to configure Glassfish in the Glassfish Admin panel and in the project panel.

There may well be better options than placing the file in the NetBeans/../config/lib/ directory.
We could, for instance include it in the deployed cde.war file. I'll explore this later, but for now I follow their instructions. There are wacky differences between what's installed in the lib dir and what's in the war file, mostly related to web server security. Feel free to explore these issues and then update this doc.

## Other required changes

### NetBeans Project settings changes

In Netbeans entry for GlassFish Server Properties, check the box for "Enable JDBC  Driver Deployment".