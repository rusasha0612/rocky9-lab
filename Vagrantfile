# Vagrantfile

Vagrant.configure("2") do |config|
  # Use Rocky Linux 9 Box
  config.vm.box = "generic/rocky9"
  
  # Prolong wait time to avoid Timeout
  config.vm.boot_timeout = 600

  # ---------------- Added Block: Global Provisioning ----------------
  # This shell script will automatically run on ALL nodes defined below
  # to force enable SSH Password Authentication.
  config.vm.provision "shell", inline: <<-SHELL
    sudo sh -c 'echo "PasswordAuthentication yes" > /etc/ssh/sshd_config.d/01-enable-pass.conf'
    sudo systemctl restart sshd
  SHELL
  # ------------------------------------------------------------------

  # Define first machine node1
  config.vm.define "node1" do |node1|
    node1.vm.hostname = "node1"
    node1.vm.network "private_network", ip: "192.168.56.10"
    node1.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = 2
      vb.gui = false # Open window mode to let you check
    end
  end

  # Define second machine node2
  config.vm.define "node2" do |node2|
    node2.vm.hostname = "node2"
    node2.vm.network "private_network", ip: "192.168.56.11"
    node2.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = 2
      vb.gui = false
    end
  end

  # Define third machine node3
  config.vm.define "node3" do |node3|
    node3.vm.hostname = "node3"
    node3.vm.network "private_network", ip: "192.168.56.12"
    node3.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = 2
      vb.gui = false
    end
  end

  # Define fourth machine node4
  config.vm.define "node4" do |node4|
    node4.vm.hostname = "node4"
    node4.vm.network "private_network", ip: "192.168.56.13"
    node4.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = 2
      vb.gui = false
    end
  end

  # Define fifth machine node5
  config.vm.define "node5" do |node5|
    node5.vm.hostname = "node5"
    node5.vm.network "private_network", ip: "192.168.56.14"

    # new LVM to extend hardisk setting(10GB)
    node5.vm.provider "virtualbox" do |vb|
      disk_file = "node5_extra_disk.vdi"
      # to check disk whether exist or not, if not, create its
      unless File.exist?(disk_file)
        vb.customize ["createmedium", "disk", "--filename", disk_file, "--size","10240"]
      end
      #set on the vb's sata controller
      vb.customize ["storageattach", :id, "--storagectl", "SATA Controller", "--port","1", "--device", "0", "--type", "hdd", "--medium", disk_file]  
      vb.memory = "1024"
      vb.cpus = 2
      vb.gui = false
    end
  end
end