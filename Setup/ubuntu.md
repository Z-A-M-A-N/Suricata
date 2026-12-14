- ```sudo apt -y install autoconf automake build-essential cargo```
- ```sudo apt -y install libjansson-dev libpcap-dev libpcre2-dev libtool```
- ```sudo apt -y install libyaml-dev make pkg-config zlib1g-dev```
- ```export PATH=/usr/lib/rust-1.89/bin:$PATH```
- ```sudo apt update```
- ```sudo apt install suricata suricata-update -y```
- ```sudo systemctl start suricata```
- ```suricata```
- ```ip -br a```  
![image](Pictures/ip-br-a.png)
- ```sudo nano /etc/suricata/suricata.yaml```  
![image](Pictures/suricata-yaml.png)
- ```sudo suricata-update```
- ```sudo systemctl start suricata```
- ```sudo systemctl status suricata```
- ```sudo systemctl stop suricata```
