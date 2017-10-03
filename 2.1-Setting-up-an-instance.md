### Launch an instance

You will need a keypair to assign to this instance

1. From the __instances__ tab, click on 'create instance'

    a) Select an m2.small flavour

    b) Select boot from image 

    c) Select the latest Ubuntu image (16.04 LTS in this case)

2. From the __access & security__ tab, 

    a) select your key pair

    b) Select ssh, http/s and port range 8888:8988 security groups if available, these can also be created later

3. From the __Availability Zone__ select the region closest to you (Melbourne in this case)

    a) If you have been allocated volume storage the instance must be in the same zone, use the advanced tab.

4. Click on __launch__ to launch the instance and wait for it to become active

    a) Note the IP address of the instance

5. From the __Volumes__ tab, attach volume storage

    a) Under __actions__ drop down menu, select __manage attachments__

    b) Select the instance, click __attach__. Look for confirmation that the volume is attached to the instance

    c) Note the path of the volume (/dev/vdb in this case)
