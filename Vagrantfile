Vagrant.configure("2") do |config|

  config.vm.box = "ubuntu/jammy64"

  # MAQUINA 1 - NGINX
  config.vm.define "nginx" do |nginx|
    nginx.vm.network "private_network", ip: "192.168.60.10"

    nginx.vm.provision "shell", inline: <<-SHELL
      apt update
      apt install -y nginx
      systemctl enable nginx
      systemctl start nginx
    SHELL
  end

  # MAQUINA 2 - PYTHON SERVER
config.vm.define "python" do |python|

  python.vm.network "forwarded_port", guest: 8000, host: 8000

  python.vm.provision "shell", inline: <<-SHELL
    apt update
    apt install -y python3
    mkdir -p /home/vagrant/web
    echo "Servidor Python funcionando" > /home/vagrant/web/index.html
    cd /home/vagrant/web
    nohup python3 -m http.server 8000 &
  SHELL

end

end

