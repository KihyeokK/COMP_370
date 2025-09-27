
## Task 1 : Steps for setting up EC2 Instance

To Launch a Ubuntu EC2 t3.micro instance
1. Create a key pair. Store the key pair locally.
2. Use a security group that allows ssh traffic from anywhere.
3. Launch the instance.

Then, access the instance using ssh
1. First change permission of the ssh file with `chmod 400 $SSH_PRIVATE_KEY_FILE_NAME`
2. Do `ssh -i $SSH_PRIVATE_KEY_FILE_NAME ubuntu@$INSTANCE_NAME_WITH_IP.compute-1.amazonaws.com`

Install apache2 and serve file
1. First update `sudo apt update`
2. `sudo apt install apache2`
3. Check apache2 configuration with `cat /etc/apache2/sites-available/000-default.conf` (which tells me that `DocumentRoot` is `/var/www/html`)
4. Then, `cd /var/www/html` to the document www root directory
5. Create the file I want to serve with `sudo vim comp370_hw3.txt`
6. Modify default port to listen at 8008: `sudo vim /etc/apache2/ports.conf`
7. Just to test from the local EC2 machine, try `curl http://localhost:8008/comp370_hw3.txt` and ensure that you get the expected file.

Allow inbound traffic to EC2 instance's 8008 port
1. Modify the Security Group that the instance is using. Add an inbound Custom TCP rule allowing 8008 port range.

Access the page from browser with:
1. http://3.80.104.43:8008/comp370_hw3.txt

Reference that helped:
- https://ubuntu.com/tutorials/install-and-configure-apache#3-creating-your-own-website
