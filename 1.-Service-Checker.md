# **Intorudction**
This page describes the a tool Service Checker. You can download [Service Checker](https://github.com/amahmoodparacha/esritools/releases/download/1.0/CheckService.zip) the tool and freely use it. 

# **Deployment**
The tool can downloaded and decompressed locally on your PC or Server. The tool needs .NET 4.5 for an execution. Make sure that the version is installed. 

# **Use of a tool**
You can launch the file "CheckServices.exe":

![](https://github.com/amahmoodparacha/esritools/blob/master/Images/00_Tool.JPG)

It is possible to connect with your ArcGIS Server, using a primary site admin account or with Portal for ArcGIS while using portal account. 

Once the connection is established, the button Launch Audit will be activated. Hence you will be able to launch an audit. At the end, the tool will generate the log file in log filoder and an excel file in output folder:

![](https://github.com/amahmoodparacha/esritools/blob/master/Images/01_Folder.JPG)

# **Report generated**

## Portal for ArcGIS

For portal, the generated report contains four informations:

![](https://github.com/amahmoodparacha/esritools/blob/master/Images/03_ResultPortal.JPG)

Thes informations are:

* All the users declared in portal
![](https://github.com/amahmoodparacha/esritools/blob/master/Images/03_1_ResultPortal.JPG)

* All the items published in portal

![](https://github.com/amahmoodparacha/esritools/blob/master/Images/03_2_ResultPortal.JPG)

* All the groups and group members

![](https://github.com/amahmoodparacha/esritools/blob/master/Images/03_3_ResultPortal.JPG)

* All federated servers with portal

![](https://github.com/amahmoodparacha/esritools/blob/master/Images/03_4_ResultPortal.JPG)

## ArcGIS Server

For ArcGIS servers, the report contains following elements:

![](https://github.com/amahmoodparacha/esritools/blob/master/Images/04_ResultServer.JPG)

* All published services withe associated parameters

https://github.com/amahmoodparacha/esritools/blob/master/Images/04_1_ResultServer.JPG

* Machines which participate in ArcGIS Server site
![](https://github.com/amahmoodparacha/esritools/blob/master/Images/04_2_ResultServer.JPG)

* Cluster configuration (machines which participate in the cluster)
![](https://github.com/amahmoodparacha/esritools/blob/master/Images/04_3_ResultServer.JPG)

* Security configurtaion of ArcGIS Server

![](https://github.com/amahmoodparacha/esritools/blob/master/Images/04_4_ResultServer.JPG)

* Enterprise geodatabse which are registered with an ArcGIS Server

![](https://github.com/amahmoodparacha/esritools/blob/master/Images/04_5_ResultServer.JPG)

* Folders which are registered with an ArcGIS Server

![](https://github.com/amahmoodparacha/esritools/blob/master/Images/04_6_ResultServer.JPG)

* Configurtaion of ArcGIS Server directories, log configurtaion and config store

![](https://github.com/amahmoodparacha/esritools/blob/master/Images/04_7_ResultServer.JPG)

* Version of ArcGIS Server

![](https://github.com/amahmoodparacha/esritools/blob/master/Images/04_10_ResultServer.JPG)

* Web Adaptors registered with ArcGIS Server

![](https://github.com/amahmoodparacha/esritools/blob/master/Images/04_11_ResultServer.JPG)