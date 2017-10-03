### Launch an instance

You will need a keypair to assign to this instance

1) From the 'instances' tab, click on 'create instance'
  
 1a) Select an m2.small flavour
  
 1b) Select boot from image 
  
 1c) Select the latest Ubuntu image (16.04 LTS in this case)

2) From the 'access & security' tab, select your key pair
  2a) Select ssh, http/s and port range 8888:8988 security groups if available, these can also be created later

3) From the 'Availability Zone' select the region closest to you (Melbourne in this case)
  3a) If you have been allocated volume storage the instance must be in the same zone, use the advanced tab.

4) Launch the instance and wait for it to become active
  4a) Note the IP address of the instance

5) From the 'Volumes' tab, attach volume storage
  5a) Under 'actions' select manage attachments
  5b) Select the instance, click 'attach. Look for confirmation that the volume is attached to the instance
  5c) Note the path of the volume (/dev/vdb in this case)
