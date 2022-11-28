RTS Thigns to do / implement

1. Fix IVRE data export 
2. Next cloud local share configuration via API calls (if possible)
3. Install Guacamole and configure VNC via API to kali for desktop in browser
4. Continue to add github packages and tools
5. Centralize all data stores across all webapps so data is centrally located. This is huge for report writing and artifact generation. 
6. Use API calls or configuration options on nextcloud to remove default clutter and link local storage folder - ideally this would look like
7. -> /opt/rts/redshare
8.  -> Samba
9.  -> NextCloud local storage
10. -> Simple HTTP browser for downloading
11. -> Centralized scanning exports from IVRE and Reconmap
12. -> artifact storage
13. Fix Reconmap issues. This project is a clusterfuck but I'll build a new RTS shortly. 
14. Figure out if I want to ask for additional setup? I think this is the right move - ask the user if they want extended configuration and if not, skip it and keep blank build of RTS. If so, then start cloning, and asking additional questions like cobalt strike cloning, tool cloning, etc. 


Create local function to clone target repository into local git - i.e., mirror repository.


https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/occ_command.html

> docker exec -t nextcloud_app runuser -u www-data -- /var/www/html/occ list
> app:enable files_external
> docker exec -t nextcloud_app runuser -u www-data -- /var/www/html/occ files_external:create --config datadir=/red-share -- red-share local null::null
> docker exec -t nextcloud_app runuser -u www-data -- /var/www/html/occ files_external:option <mount id> enable_sharing true
> docker exec -t nextcloud_app runuser -u www-data -- /var/www/html/occ files_external:option 3 previews true
> docker exec -t nextcloud_app runuser -u www-data -- /var/www/html/occ files_external:option 3 filesystem_check_changes 1

** The above is done

* Use occ to set skeleton to /red-share


# setup metasploit shared database over the network

Steps to fix msfdb
1. Initialize database on RTS using 'sudo msfdb init'
2. Reconfigure postgresql.conf "/etc/postgresql/14/main/postgresql.conf' to change listen_address to listen_address = '*'
3. Reconfigure pg_hba.conf to change IPV4 listening address to 
	host    all             all             all                       scram-sha-256
4. Change msf user password using:
sudo -u postgres psql -c "ALTER USER msf PASSWORD 'rtspassw0rd';"
5. Connection string looks like:
db_connect msf:rtspassw0rd@rts.lan:5432/msf 

Need to add this into RTS in order to allow linkage of operators into one central MSF database hosted by RTS.


***


# Proxying capability from RTS to targets
microsocks (socks 5 implementation for proxying)
microsocks -i 0.0.0.0 -1 -b -p 1081 -u rts -P rtspassw0rd &

tinyproxy + configuration file
Port 1080
Listen 192.168.0.212
Timeout 600

***


# Kali over the web

guacamole - 
I definitely want to add this as a docker implementation that forwards to an vncserver running on the host. So I'll need to add vncserver implementation as well. Setting this up manually was a pain. Docker will be much better. 


***


# Clone popular scripts and exploits locally

1. Clone Linux enumeration scripts into local git 
2. Clone MacOs enumeration scripts into local git
3. Clone Windows enumeration scripts into local git
4. Clone popular Linux/Windows binary exploits into local git


***



# Attempt to get Reconmap going
Title says it all