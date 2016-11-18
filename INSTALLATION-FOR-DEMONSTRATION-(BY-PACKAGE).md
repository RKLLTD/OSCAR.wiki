# How to Install OSCAR using the Debian Package

[OSCAR Manual Instructions](http://oscarmanual.org/15/developers/installation/reference)

Note: The instructions advise the use of the Debian Jessy Linux distribution. The steps here used ubuntu 14.04.03 LTS amd64 instead --- this did not cause an issue. The instructions were tried using a Virtual Box (VBox) virtual machine (VM).

1. Create a new VBox Linux VM
2. Mount a new optical drive and load a distribution iso on your host machine (this must be downloaded beforehand)
3. Do not encrypt the guest drive (this is not production - and so we did not test this feature)
4. Install updates as part of install (updates are often required and this configuration proved successful in the trial deployment)
5. Enable LVM (this configuration proved successful in the trial deployment)
6. Install Ubuntu (took ~5 minutes in the trial deployment)
7.  **DON'T UPGRADE** --- Upgrading will advance your Ubuntu platform from 14.04 LTS to 16LTS will cause problems with the OSCAR deployment.
8. Install Guest Additions
  1. Host toolbar -> Devices -> Insert Guest Additions CD Image (on OSX)
  2. Run guest additions
  3. Reboot
  4. Adjust screen resolution
  5. Host toolbar -> Devices -> Shared Clipboard -> Bidirectional
  6. Host toolbar -> Devices -> Drag and Drop -> Bidirectional
9. Click the Ubuntu Icon - Search for terminal
10. Install OSCAR
  1. install java as per the [OSCAR Manual Instructions](http://oscarmanual.org/15/developers/installation/reference) instructions
  2. install vim so you can edit your /etc/profile
  3. install wkhtmltopdf as per the [OSCAR Manual Instructions](http://oscarmanual.org/15/developers/installation/reference) instructions
  4. install tomcat and mysql as per the [OSCAR Manual Instructions](http://oscarmanual.org/15/developers/installation/reference) instructions
  5. install the OSCAR debian package as per the [OSCAR Manual Instructions](http://oscarmanual.org/15/developers/installation/reference) instructions 
    * The debian package deployment will dynamically determine your region
    * In the trial deployment the demo data option was enabled
  6. Access OSCAR through a browser on the guest machine - https://localhost:8443/oscar/index.jsp
  7. login - oscardoc/mac2002/1117
11. This whole process should take roughly 1hr/1hr30min
