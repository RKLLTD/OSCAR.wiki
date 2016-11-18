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
