# ANSIBLE-Assignment
this will the ansible-assignment

STEP 1 — Move your PEM key to a safe location

mkdir -p ~/aws_keys

cp /mnt/c/Users/dell/Downloads/ubuntu_vm.pem ~/aws_keys/

chmod 400 ~/aws_keys/ubuntu_vm.pem

STEP 2 — Test Ansible connectivity

ansible -i inventory.ini web -m ping

STEP 3 — Deploy Node.js app using Ansible

ansible-playbook -i inventory.ini playbook.yml

STEP 4 — SSH into EC2

ssh -i ~/aws_keys/ubuntu_vm.pem ec2-user@65.1.112.139

STEP 5 — Go to your app folder

cd /home/ec2-user/node-app

npm start

SOLUTION 1 — Run app in background

ps -ef | grep node

SOLUTION 2 — Allow port 3000 in EC2 Security Group

Go to AWS Console → EC2 → Security Groups

Add new rule:

Type	Port	Source
Custom TCP	3000	0.0.0.0/0

 FINAL STEP — Open in Browser

Use this:

http://65.1.112.139:3000
