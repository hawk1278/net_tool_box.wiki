Welcome to the net_tool_box wiki!
#!/bin/sh
##############
#
# This script will pull ip/subnets for various countries along with 
# known malware, spam, and adware domains/ip's
#
# The script is ran via cron and updated nightly
###############################

countries="cn
pk
kp"

for country in $countries
do
  wget -q --no-check-certificate -O ${country}.lst  http://www.ipdeny.com/ipblocks/data/countries/${country}.zone
done

wget -q --no-check-certificate -O zeus.lst https://zeustracker.abuse.ch/blocklist.php?download=badips
wget -q --no-check-certificate -O ransomware.lst https://ransomwaretracker.abuse.ch/downloads/RW_DOMBL.txt

sed -i -e '/^#/d' zeus.lst
sed -i -e '/^\r/d' zeus.lst
sed -i -e '/^#/d' ransomware.lst
sed -i -e '/^\r/d' ransomware.lst