# Welcome to RKL's OSCAR wiki!

## How to Install OSCAR by script - Gives you code level access but no development tools

[script](https://github.com/RKLLTD/OSCAR/blob/master/oscar_setup.sh)
## How to Install OSCAR DEB
http://oscarmanual.org/15/developers/installation/reference

** I'm actually following DEB instructions on ubuntu 14.04 LTS --- not a perfect match but it should work
I started with ubuntu-14.04.3-desktop-amd64.iso
I'm using virtual box

Start time 2:40PM
1. New VM - Linux - mound a new optical drive and pick the iso out of the browse options

2. I'm not doing something production so I'm not encrypting

3. I'm installing updates as part of install

4. I am using LVM

5. Ubuntu install start time 2:45PM (on campus connection) finished at 250PM

6. DON'T UPGRADE --- moving to 16LTS will cause you grief

7. In the host toolbar --- Devices -> Insert Guest Additions CD Image ---- I'm on OSX

8. Run guest additions

9. Reboot

10. Adjust screen resolution

11. In the host toolbar - Devices -> Shared Clipboard -> Bidirectional

12. In the host toolbar - Devices -> Drag and Drop -> Bidirectional

13. Click the Ubuntu Icon - Search for terminal

14. Now 3:00PM - now we start the OSCAR instructions --- Interuption until 4:00PM

15. install java as per instructions

16. install vim so you can edit your /etc/profile

17. install wkhtmltopdf as per instructions

18. install tomcat and mysql as per instructions

19. install deb as per instructions -it figures out your region dynamically -I opted to install demo data

20. access OSCAR - https://localhost:8443/oscar/index.jsp

21. login - oscardoc/mac2002/1117

and done --- 5:11pm

actual time taken roughly 1hr/1hr30min

## How to Install OSCAR for Development
https://github.com/scoophealth/SCOOP-doc/wiki/OSCAR-Setup-Guide

## OSCAR Manual
http://oscarmanual.org/

## Architecture Notes
http://simbioses.ca/wiki/doku.php?id=architecture

## OSCAR Maintenance Tips

###lock yourself out?
mysql> update security set b_LocalLockSet=0 where user_name='oscardoc';

###get rid of expiry
mysql> update security set b_ExpireSet=0 where user_name='oscardoc';

##Development Tips

###Marc Dumontier's Instructions on how to patch a feature commit for merging (Tested once for CDA Feaature)

1. login to gerrit [oscartools]
2. go to your commit
3. copy the download link in the top right for checkout
``git fetch ssh://username@source.oscartools.org:29418/oscar refs/changes/path/to/commit && git checkout FETCH_HEAD''
4. clone the repository, or if you have one already with no unsaved work, that's fine too
5. cd <my_repo>
6. git fetch ssh://username@source.oscartools.org:29418/oscar refs/changes/path/to/commit && git checkout FETCH_HEAD
7. git rebase -i origin/master
8. this will finish, or likely not, and you will have conflicts
9. git status
9.a. the last set of files are the ones with conflicts..so for example
``git add src/main/resources/oscar_mcmaster.properties'' #do this after editing the file and fixing the conflict
10. if you do that for all the files, and do a git status again, you shouldn't have anything left in that section
11. git rebase --continue
12. should say it successfully rebases it
13. then push to refs for code review again
``git push ssh://username@source.oscartools.org:29418/oscar HEAD:refs/changes/path/to/change''

###Trouble shooting issues with OSCAR user running unit tests locally

Marc Dumontier informs OSCAR Devel on 2012-03-02 21:58:04
That ``if you want to build the project and skip the tests run maven with"
    -Dmaven.test.skip=truehttps://sourceforge.net/p/oscarmcmaster/mailman/message/28922315/
``and that The tests will need the mysql user 'oscar' (with password 'oscar') to have
full priviliges to oscar_test database to run. If you want to override username, password, db name, just change the
variables in src/test/resources/over_ride_config.properties."

###Improve Unit testing performance (courtesy of Raymond Rusk)

Add the following into your /etc/mysql/my.cnf file in [mysqld] section:

&#35; Added so Oscar unit tests don't fail due to foreign key constraints

default-storage-engine = myisam

&#35; Added to speed up MySQL unit testing in Oscar

skip-sync-frm   = OFF

###Need to Build in Spite of Unit Test Failures?

You can force creation of the war regardless of error by passing mvn this command-line switch: -Dmaven.test.failure.ignore=true.

###SQL Grammar Exception

Likely a race condition with unit tests. Turn the hibernate.show_sql flag in oscar_mcmaster.properties on for more verbose output from the build.

&#35; true : enable showing sql statement
&#35;false : disable showing sql statement
hibernate.show_sql=true

###Accept Self Signed Cert
git -c http.sslVerify=false clone https://domain.com/path/to/git

###Output test errors to console
Maven classifies JUnit issues in two wasy --- test failures as "Failures" and unexpected exceptions as "Errors". To display the exceptions on the console use the surefire.useFile flag
mvn clean test -Dsurefire.useFile=false

###org.apache.tomcat.util.bcel.classfile.ClassFormatException: Invalid byte tag in constant pool
http://stackoverflow.com/questions/23541532/org-apache-tomcat-util-bcel-classfile-classformatexception-invalid-byte-tag-in

###INFO: validateJarFile(/var/lib/tomcat7/webapps/CPTService/WEB-INF/lib/tomcat-embed-el-7.0.52.jar) - jar not loaded. See Servlet Spec 2.3, section 9.7.2. Offending class: javax/el/Expression.class

tried switching JSTL dependency to provided --- resulted in breakage

valuable info about how to determine/set your version
http://askubuntu.com/questions/428772/how-to-install-specific-version-of-some-package/428778

how to fix this ... trying now
http://askubuntu.com/questions/339169/how-to-install-tomcat-7-0-42-on-ubuntu-12-04-3-lts

I'm using 7.0.52 and the CPTSerivce works --- trying to get the same version from here
https://archive.apache.org/dist/tomcat/tomcat-7/v7.0.52/bin/

We also have differing versions of ubuntu for Fieran's dev system vs the CWH production system
14.04LTS in dev - 12.04LTS in production. This also explains the difference in the tomcat version.

this suggests you can't do point release upgrades of ubuntu
http://askubuntu.com/questions/798456/is-it-possible-to-upgrade-to-a-specific-lts-version

This difference in ubuntu version seems likely to be a core problem which will continue, so I chose to upgrade ubuntu using these instructions
https://www.digitalocean.com/community/tutorials/how-to-upgrade-ubuntu-12-04-lts-to-ubuntu-14-04-lts

which should get me to 14.04 from 12.04 -- it does

#what version of ubuntu am I using
lsb_release -a

#what version of tomcat am I running?
in CATALINA_HOME ./catalina.sh version

#interesting factoid:
http://stackoverflow.com/questions/30929098/spring-boot-war-file-gets-404-on-ec2

"You are running your external tomcat under a Java 1.7 JRE, while having compiled your code against 1.8.

Strangely, there is no error, and the app appears in the manager app, but then you get a 404 when you're trying to access it.

One way to confirm this is to look at your tomcat log output, you won't see the Spring Boot banner.

To solve this you can compile your code against Java 1.7."

discovered that though java home is 1.8, tomcat is running 1.7 anyway --- java home is 1.8 for me and for root, but the initd file is show that the real java home is ignored
https://www.mkyong.com/tomcat/find-out-tomcat-is-using-which-jdk-or-java_home/

The answer --- 
On my production machine, ROOT was running with JAVA_HOME as oracle java 8 ... so was my user ... however, tomcat was being started as a service --- sudo service tomcat7. The environment of my local user did not translate to sudo without the -E flag --- even then, the environment does not translate to the service.  You either need to edit the startup script as described by Mkyong https://www.mkyong.com/tomcat/find-out-tomcat-is-using-which-jdk-or-java_home/ or, as I did and verified, you need to edit /etc/default/tomcat7 to explicitly set JAVA_HOME for the tomcat7 service. What tipped me off to this was a good tip to use ps -ef | grep tomcat7 to explore the process list to ensure that I knew without a doubt what version of JAVA tomcat was actually running. This is a particular problem with Spring Boot as I understand it. The failure is silent --- not reported in the CATALINA log. Java alternatives won't help as it reflects user configuration --- not tomcat7 service configuration. Perhaps someone  more familiar with unix sys admin can fill in more details here. 

Posted by me here as well --- https://coderanch.com/t/672085/Tomcat#3142881

#JDBC Driver not found
Next Problem -
Caused by: java.lang.ClassNotFoundException: com.mysql.jdbc.Driver

No clear answer for this so far --- was using the mysql connector as per how it is done is OSCAR
Moving to the Tomcat JDBC connector to see if it makes a difference - *DON'T -- doesn't make sense https://mvnrepository.com/artifact/org.apache.tomcat/tomcat-jdbc/9.0.0.M11

New Error Message -

There was an unexpected error (type=Internal Server Error, status=500).
Could not get JDBC Connection; nested exception is java.sql.SQLException: Unable to load class: com.mysql.jdbc.Driver from ClassLoader:WebappClassLoader context: /CPTService delegate: false repositories: /WEB-INF/classes/ ----------> Parent Classloader: org.apache.catalina.loader.StandardClassLoader@1876d2ec ;ClassLoader:WebappClassLoader context: /CPTService delegate: false repositories: /WEB-INF/classes/ ----------> Parent Classloader: org.apache.catalina.loader.StandardClassLoader@1876d2ec

the tomcat jdbc thing is really just an interface --- you need specifics to connect to your chosen dbms
in CATALINA_HOME/lib you'll find the shared resources. This is full of symlinks to the jars in /usr/share/java

check /usr/share/java --- you'll probably have a mysql connector jar in there --- add a symlink in the tomcat shared libs in CATALINA_HOME

from CATALINA_HOME/libsudo 

ln -s ../../java/mysql-connector-java-5.1.28.jar mysql-connector-java-5.1.28.jar

*NOTE - if you use the full path, the link will show as read. if you use the relative path --- in keeping with the other links --- it will show as sky blue like the rest

this fixes the problem

#NEXT ISSUE
Could not get JDBC Connection; nested exception is java.sql.SQLException: Access denied for user 'cpt'@'localhost' (using password: YES)

mysql -uroot -p
use mysql;
select User from user;

--- haven't added cpt user (usr pass cpt cpt) --- better security for production

create user 'cpt'@'localhost' identified by 'cpt';

grant select on cpt.* to 'cpt'@'localhost';