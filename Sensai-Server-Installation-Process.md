We mostly follow the instructions for MySQL at http://infocenter.pentaho.com/help/index.jsp

See the section "Install with your own BA Repository"

[Prepare Environment]

[Initialize Repository]

[Configure Repository]

[Glassfish Setup Modifications]

Do the "Download and Install H2 JDBC Drivers" step.
Nothing else below that step matters for us. Instead, we need to configure Glassfish in the Glassfish Admin panel and in the project panel.

[NetBeans Project settings changes]

In Netbeans entry for GlassFish Server Properties, check the box for "Enable JDBC  Driver Deployment".
