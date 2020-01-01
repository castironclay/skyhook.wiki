# Vagrant<br>
[Vagrant](https://www.vagrantup.com/intro/index.html) is used in this project for a couple of reasons. One reason is I do most of development on a Mac but I want to ensure everything runs on more of a Debian based OS. The second reasons is it gives me the same development environment every time.

### Vagrant project files
[Vagrantfile](https://github.com/castironclay/single_stack/blob/master/vagrant/Vagrantfile)<br/>
Above is a link to the file for the project and below is the output of that file. 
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


