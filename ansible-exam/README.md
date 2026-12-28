In order to run the ansible playbook do the following steps:

Create in AWS one Ec2 instance with RedHAat (CentoS) based AMI and another Ec2 instance Debian based AMI (Ubuntu) 
Update the created server's IPs  in the inventory file. 

login to the AWS console of each instance and paste the  content of the corresponsing public key to ~/.ssh.authorized_keys:
- The content of server_key.pub  to the Ubuntu's file.
- The content of the  id_rsa_fips.pub to the CentOS's file.

In the console  of each server run the command:
sudo visudo 
 
To the visudo file of the CentOS add the line:
 
    ec2-user    ALL=(ALL)       ALL

To the visudo file of the Ubuntu add the line:

    ubuntu    ALL=(ALL:ALL) ALL


Pull the project from the git repository to the Ansible Controller.


On the console of the Ansible Controller run the command:

ansible-playbook site.yml --ask-vault-pass

The git repository of the project , the server_key.pub id_rsa_fips.pub keys and Ansible password will be sent to the projects reviewer by email. 