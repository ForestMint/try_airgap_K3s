$ vagrant up

$ vagrant ssh

$ ping www.yahoo.com -c 3

$ sudo curl -Lo /usr/local/bin/k3s https://github.com/k3s-io/k3s/releases/download/v1.30.0%2Bk3s1/k3s
$ sudo chmod +x /usr/local/bin/k3s

$ curl -Lo install.sh https://get.k3s.io
$ chmod +x install.sh

$ INSTALL_K3S_SKIP_DOWNLOAD=true ./install.sh

$ sudo systemctl status k3s.service

$ k3s --version

$ sudo apt-get update

$ sudo apt-get install wireshark

$ wireshark --version

$ wireshark --list-interfaces

$ wireshark -D
