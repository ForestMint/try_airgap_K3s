
########################################################################################################################################
###########################                               On the host machine                                        ###################
########################################################################################################################################

# if the Vagrantfile does not already exist
$ vagrant init almalinux/9 --box-version 9.6.20250522

$ vagrant up

$ vagrant ssh

########################################################################################################################################
###########################                               On the target machine                                      ###################
########################################################################################################################################


###########################################################################################################
#       Run the following commands tha majority of which are from https://docs.k3s.io/installation/airgap #
###########################################################################################################

# get the binary from https://github.com/k3s-io/k3s/releases/tag/v1.30.0%2Bk3s1
$ sudo curl -Lo /usr/local/bin/k3s https://github.com/k3s-io/k3s/releases/download/v1.30.0%2Bk3s1/k3s
$ sudo chmod +x /usr/local/bin/k3s
$ file /usr/local/bin/k3s

$ curl -Lo install.sh https://get.k3s.io
$ chmod +x install.sh
$ file install.sh

# isolate your VM from the internet by the mean you like to make sure the script install.sh will be able to make no call to resource accessible through the internet

# then run the following command to check it is actually isolated from the internet
$ ping 8.8.8.8 -c  3
# it should fail like
#From 10.0.2.2 icmp_seq=1 Destination Net Unreachable
#From 10.0.2.2 icmp_seq=2 Destination Net Unreachable
#From 10.0.2.2 icmp_seq=3 Destination Net Unreachable

$ INSTALL_K3S_SKIP_DOWNLOAD=true ./install.sh

###########################################################################################################
###########################       Check install success ###################################################
###########################################################################################################

$ sudo systemctl status k3s

$ k3s --version
# should print
#k3s version v1.30.0+k3s1 (14549535)
#go version go1.22.2
