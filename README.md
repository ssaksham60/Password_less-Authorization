# Password_less-Authorization
configure the password less authorization for ansible

In ansible server 
Run
ssh-keygen     # it will create the id_rsa, id_rsa.pub, authorized key , host key in /home/ubuntu/.shh
now in remote machine 
Run- ssh-keygen 

In ansible server 
Copy id_rsa_pub # copy this public key
Paste in authorised key in remote machine

now check 
ssh <remote private ip >
.now you can access remote machine without password 
