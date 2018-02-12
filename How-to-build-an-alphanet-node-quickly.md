Here is a procedure for building a Tezos alphanet node from scratch.
It runs using docker and syncs quickly by starting with checkpoint of the chain data

## Create new Linode 2048 instance at Fremont CA.

Linode is not essential, it's just what I know.  We use a "2048" instance (2G RAM) because 1G is not enough; OOM errors. Select the Fremont location because they have block storage available (not needed here; future-proofing).

Configure with Debian 9 image. Set root password. Boot.

Ssh in, upgrade, and configure tezos user as usual. Reboot.
```
$ ssh root@173.255.xxx.xxx
$ apt-get update
$ apt-get upgrade -y

$ adduser tezos
$ adduser tezos sudo
$ /sbin/reboot
```
+ ssh in as tezos user.

+ Install docker-ce.

    https://docs.docker.com/install/linux/docker-ce/debian/

    sudo apt-get install \
	 apt-transport-https \
	 ca-certificates \
	 curl \
	 gnupg2 \
	 software-properties-common

    $ curl -fsSL https://download.docker.com/linux/$(. /etc/os-release; echo "$ID")/gpg | sudo apt-key add -

    sudo apt-key fingerprint 0EBFCD88

    sudo add-apt-repository \
       "deb [arch=amd64] https://download.docker.com/linux/$(. /etc/os-release; echo "$ID") \
       $(lsb_release -cs) \
       stable"

    sudo apt-get update

    sudo apt-get install docker-ce

    sudo docker run hello-world

+ Allow tezos user to run docker

    sudo groupadd docker

    sudo usermod -aG docker tezos

Log out and ssh back in to get the docker group membership.

    docker run hello-world

    sudo systemctl enable docker

+ install alphanet script

    See http://doc.tzalpha.net/introduction/alphanet.html

    wget https://raw.githubusercontent.com/tezos/tezos/alphanet/scripts/alphanet.sh
    chmod a+x alphanet.sh

    ./alphanet.sh start

Wait for message saying "Waiting for the node to synchronize with the network...". 

Hit ^C. Stop the node.

    ./alphanet.sh node stop

Get the blockchain data:

    wget https://www.dropbox.com/s/crfx4guj3hsifji/alphanet-20180211T2048.zip?dl=0  

About 3.4GB. 

Expand downloaded zip (renaming to fix bad suffix):

    mv alphanet-20180211T2048.zip\?dl\=0 alphanet-20180211T2048.zip
    sudo apt-get install unzip
    unzip alphanet-20180211T2048.zip

Remove stub chain data:

    ./alphanet.sh
    cd /var/run/tezos/node
    sudo rm -r context store
    exit


Copy in the downloaded chain data:

    docker cp store tezos-alphanet:/var/run/tezos/node
    docker cp context tezos-alphanet:/var/run/tezos/node

Fix file ownership:

    ./alphanet.sh shell
    cd /var/run/tezos/node
    sudo chown -R tezos context store
    exit

Try again with bootstrapped chain data:

    ./alphanet.sh restart

