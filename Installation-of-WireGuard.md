## WireGuard Installation Guide

### Step 1:
First, you must create a WireGuard interface with keys. **Take note of the generated public key as you will need it to connect to the server later!**

````
# run generate pki wireguard key-pair install interface wg01
````

### Step 2:
Next set an address, description and port for this interface:

````
set interfaces wireguard wg01 address 192.168.0.2/30 description "road warrior VPN"
set interfaces wireguard wg01 address 192.168.0.2/30 port 2345
````

### Step 3:
Then, generate a key pair for a peer. Take note of the private key as it is needed to connect later.

````
# run generate pki wireguard key-pair 
````

### Step 4:
After make a client for your traveler, the allowed ip in this config is the IP it will be assigned on the wg01 network. Use the public key from step 3.

````
set interfaces wireguard wg01 peer traveler allowed-ips 192.168.0.10/32
set interfaces wireguard wg01 peer traveler persistent-keepalive 15
set interfaces wireguard wg01 peer traveler public-key “<PUBKEYFROMSTEP3>”
````
### Step 5:
Now install Wireguard on the windows client! To do this, simply download the client from the Wireguard website, then run the installer as an administrator.  

### Step 6:
Configure the file like so, use the private key from step three and the public key from step one. The address on the interface should be the same one assigned in step four. The allowedIPs are IPs you want the thing to talk to once it reaches the VPN. The endpoint is the public IP of the server

````
[Interface]
PrivateKey = REDACTEDKEYFROMSTEPTHREE
Address = 192.168.0.10/32

[Peer]
PublicKey = REDACTEDKEYFROMSTEPONE
AllowedIPs = 172.16.200.11/28
Endpoint = 192.0.2.1:2224
````

### Step 7: 
Set up firewall rules to allow remote Wireguard connections into edge, rdp to fw-mgmt out of wg, and rules to allow rdp into mgmt02. Initially we wanted to have both management 2 and traveler on the VPN, however, if we did this, there wouldn't be any firewall between the two hosts allowing traffic other than RDP over the tunnel.