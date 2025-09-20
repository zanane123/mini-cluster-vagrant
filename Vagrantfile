# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Box CentOS Stream 9
  config.vm.box = "centos/stream9"

  # Par défaut, /vagrant dans la VM pointe sur ce dossier
  # (tu peux y déposer des scripts depuis Windows)

  # Ressources par défaut (modifiable)
  config.vm.provider "virtualbox" do |vb|
    vb.memory = 1024
    vb.cpus   = 1
  end

  # -------- VM WEB (Apache) --------
  config.vm.define "web1" do |web|
    web.vm.hostname = "web1.local"
    web.vm.network "private_network", ip: "192.168.56.10"
    web.vm.network "forwarded_port", guest: 80, host: 8080, auto_correct: true
    web.vm.provision "shell", inline: <<-SHELL
      set -e
      dnf -y update
      dnf -y install sudo httpd
      systemctl enable --now httpd
      echo "<h1>Bienvenue sur WEB1 ($(hostname))</h1>" > /var/www/html/index.html
      usermod -aG wheel vagrant
      echo '%wheel ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/99_wheel
      chmod 440 /etc/sudoers.d/99_wheel
    SHELL
  end

  # -------- VM DB (MariaDB) --------
  config.vm.define "db1" do |db|
    db.vm.hostname = "db1.local"
    db.vm.network "private_network", ip: "192.168.56.11"
    db.vm.provision "shell", inline: <<-SHELL
      set -e
      dnf -y update
      dnf -y install sudo mariadb-server
      systemctl enable --now mariadb
      usermod -aG wheel vagrant
      echo '%wheel ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/99_wheel
      chmod 440 /etc/sudoers.d/99_wheel
    SHELL
  end

  # -------- VM MONITOR (Cockpit) --------
  config.vm.define "monitor1" do |mon|
    mon.vm.hostname = "monitor1.local"
    mon.vm.network "private_network", ip: "192.168.56.12"
    mon.vm.network "forwarded_port", guest: 9090, host: 9090, auto_correct: true
    mon.vm.provision "shell", inline: <<-SHELL
      set -e
      dnf -y update
      dnf -y install sudo cockpit htop
      systemctl enable --now cockpit.socket
      echo 'vagrant:vagrant' | chpasswd
      usermod -aG wheel vagrant
      echo '%wheel ALL=(ALL) NOPASSWD: ALL' > /etc/sudoers.d/99_wheel
      chmod 440 /etc/sudoers.d/99_wheel
    SHELL
  end
end

