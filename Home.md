Welcome to the vr wiki!  
Here are first steps to install vr  
1.  $> git clone https://github.com/thevpc/vr.git  
2.  Use your preferred IDE (netbeans suites best for ideal maven support) to open all pom projects  
3. build maven project 'vain-ruling-builder'  
4. start local debry database server  
5. run/deploy maven project 'vr-app-web'  
6. application will start with bizarre look this is expected because filesystem (where css files are located for instance) has to be configured. so now open a connection to created VR database (default is jdbc url = "jdbc:derby://localhost:1527/vr" user="vr" and password="vr") and issue SQL command "  Update VR.APP_PROPERTY set PROPERTY_VALUE='$$$/vr/runtime/filesystem/' where PROPERTY_NAME='System.FileSystem'  " while replacing $$$ with the folder where vr has been installed   
7. Now restart tomcat server  
8. All should be okkay, just connect as login="admin" and password="admin" for default credentials  


