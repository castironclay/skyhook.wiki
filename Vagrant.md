# Vagrant<br>
[Vagrant](https://www.vagrantup.com/intro/index.html) is used in this project for a couple of reasons. One reason is I do most of development on a Mac but I want to ensure everything runs on more of a Debian based OS. The second reasons is it gives me the same development environment every time.

## Vagrant project files
[Vagrantfile](https://github.com/castironclay/single_stack/blob/master/vagrant/Vagrantfile)<br>
Above is a link to the file for the project and below is the output of that file.<br>
```
Vagrant.configure("2") do |config|
  config.vm.box = "hashicorp/bionic64"
  config.vm.synced_folder "../../single_stack", "/single_stack"
  config.vm.provision "file", source: "~/.bash_profile", destination: "/home/vagrant/.bash_profile"
  config.vm.provision "file", source: "~/.config/gcloud/terraform-252704-919d7f9117e4.json", destination: "~/.config/gcloud/terraform-252704-919d7f9117e4.json"
  config.vm.provision :shell, path: "bootstrap.sh"
end
```
1. ```config.vm.box = "hashicorp/bionic64"```<br>
Image used from the Vagrant cloud<br>
2. ```config.vm.provision "file", source: "~/.bash_profile", destination: "/home/vagrant/.bash_profile"```<br>
This is needed because I create all required environment variables in my .bash_profile on the local machine. The command simply moves that file to the Vagrant VM upon provisioning so the correct variables are available for Terraform to use.<br>
3. ```config.vm.provision "file", source: "~/.config/gcloud/terraform-252704-919d7f9117e4.json", destination: "~/.config/gcloud/terraform-252704-919d7f9117e4.json"```<br>
Moving the required file to interact with Google Cloud Platform via Terraform.<br>
4. ```config.vm.provision :shell, path: "bootstrap.sh"```<br>
Execute bootstrap.sh to provision VM. Bootstrap.sh is co-located with the Vagrantfile within the project directory structure.<br>
***
[Bootstrap.sh](https://github.com/castironclay/single_stack/blob/master/vagrant/bootstrap.sh)<br>
Above is a link to the file for the project and below is the output of that file.<br>
```
#!/usr/bin/env bash
apt-get update
apt-get upgrade
apt-get install -y zip screen net-tools sshuttle python3-pip open-vm-tools
pip3 install --upgrade ansible
FILE=/usr/local/bin/terraform
# Use Terraform 0.12.15
if [ -f $FILE ]; then
  echo "Terraform already present"
else
  wget https://releases.hashicorp.com/terraform/0.12.15/terraform_0.12.15_linux_amd64.zip
  unzip terraform_0.12.15_linux_amd64.zip
  mv terraform /usr/local/bin
  terraform version
fi
echo "Provisioning Complete!"
```
This file needs no real explanation other than it is executed to provision everything I will need on the VM. It also specifies a specific version of Terraform to keep that consistent and allows me to upgrade in a controlled way when I'm ready.<br>
