Welcome to the port-ping-application-in-ns-3-DCE wiki!

October-12-2017 to October-16-2017:

Completely downloading the source code for the ns-3-dce and tried the installation of DCE and tried to understand the working with dce.

October-16-2017 to October-21-2017:

The installation of ns3-dce was incompatible with two ubuntu versions in our PCs and hence tried the installation in a different way by setting the path in "ns3/%_%.h" as we have searched in different sources about the issue. The process involved editing about 120 files in the ns3 directory. But there was no use, so better do not follow the editing of the internal files of dce!

October-22-2017 to November-15-2017:

Discussed issues with Teaching Assistant and 
Complete the following after downloading Source from standard source:
1- Clear all the incomplete files, locks, before starting the process by reading from https://www.tecmint.com/fix-unable-to-lock-the-administration-directory-var-lib-dpkg-lock/
2- Check all the necessary files required by viewing through this: bake.py check and bake.py show
If all the requirements are done, you are good togo, or else it is necessary to install of them!
During any failures, this discussion is really helpful- so follow this https://groups.google.com/forum/#!topic/ns-3-users/WFVZcp6HI8o and https://groups.google.com/forum/#!topic/ns-3-users/Ns5E8AM8pA4
3- Now after bake.py download and build would be successful- make sure to have compatible python, gcc and g++ compilers with your ubuntu version.
Having more than one version of Python is always an issue.
4- Now, after build is successful check the following-
 https://www.nsnam.org/docs/dce/manual/singlehtml/index.html and try run the simple UDP.

November-15-2017 to November-18-2017:

Took help of Teaching Assistant in some ping port application and completed demonstration of ping port

November-30-2017:

Completed task of ping-dumbell and demostrated it to the teaching Assistant.
