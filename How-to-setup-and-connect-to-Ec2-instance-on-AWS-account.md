1. Login to Aws Management console
2. Choose the region based on our location
3. Open EC2 Services, then the instances
4. Click on ‘Launch Instance’
5. Then you can see a list of AMI (both paid and free). It is just an image on the cloud.
6. Select any AMI from the list, I am using the ‘Ubuntu’ image for Codify.
7. Select the instance type, based on your requirements. This instance mentions how much of memory and storage capacity is being installed.
8. Configure the instance or go ahead with the default settings. During the configuration make sure that the shutdown behavior is ‘stop’.
9. Then proceed with the storage configuration, default of 8 Gb is provided, add more storage if required.
10. Configure the security groups, provide the port number, and perform restrictions on the IP address. You can allow only specific IP address.
11. Review the changes and launch the instance.
12. If you already have a key value pair, use that pair. Else, create one and download the pem file. This file is important as you need this to connect to the instance. 
13. Once you have the file downloaded, launch the instance and you can see the instance in the ec2 dashboard.
14. You can see the instance is up and running, you can either connect to this instance through putty using the pem file or the AWS console.
15. Open the instance in the ec2 dashboard, click on connect which opens the ubuntu server terminal and can run any commands.
16. Other way of connecting to the instance is putty, which is an additional software we need to download on the local machine.
17. Launch the putty gen, select the type of key to generate is ‘RSA’, then load the pem file you have downloaded while creating the instance. Then save the private key it has generated which is in ppk extension.
18. Launch the putty application, then enter the instance host name and port number as 22. The instance hostname can be found in AWS console -> select instance -> connect -> SSH Client.
19. Now under connection -> SSH -> Auth, we provide our private key and click open which will connect to the AWS instance.