PGBouncer is an important part of this setup. In this case, PGBouncer should be installed, configured and used on the client side.
For using PGBouncer:
* Install pgbouncer. On a server wth the PostgresPURE repo available, you can use yum install pgbouncer.
* Edit the pgbouncer config file. For PostgresPURE distribution, this is on /etc/pgpure/pgbouncer/conf/pgbouncer.conf
    * Add or modify a line for database connection.
    * set host= in the databases section to the DNS A-record that holds all IPs of all db servers of the replicated cluster ($pure_repmgr::dnsname, in the example below, testdb2.test is used).
* Start pgbouncer (See below)
* Add corresponding lines in the pg_hba files of the database clusters, so that database connections from the host with pgpool are accepted...
# Example config
    [databases]
    postgres = host=testdb2.test port=5432 user=postgres
    * = host=testdb2.test port=5432
    
    [pgbouncer]
    listen_port = 5432
    listen_addr = 127.0.0.1
    auth_type = trust
    auth_file = /etc/pgpure/pgbouncer/conf/pgbouncer.auth
    admin_users = postgres
    logfile = /var/log/pgpure/pgbouncer/pgbouncer.log
    pidfile = /var/run/pgbouncer/pgbouncer.pid
    user=pgbouncer
# Example auth
    "postgres" ""
Of coarse, you should add auth lines for application users too...
# Starting pgbouncer
    sudo -u pgbouncer /usr/pgpure/pgbouncer/bin/pgbouncer -d /etc/pgpure/pgbouncer/conf/pgbouncer.conf
# Starting pgbouncer with a systemd unit file
You can use the following as a unit file:
    [Unit]
    Description=PostgreSQL connection pooler
    After=network.target
    
    [Service]
    Type=simple
    
    User=pgbouncer
    Group=pgbouncer
    
    ExecStart=/usr/pgpure/pgbouncer/bin/pgbouncer /etc/pgpure/pgbouncer/conf/pgbouncer.conf
    ExecReload=/bin/kill -SIGHUP $MAINPID
    
    # Give a reasonable amount of time for the server to start up/shut down
    TimeoutSec=300
    
    # Disable OOM kill on the pgbouncer proces
    OOMScoreAdjust=-1000
    
    # Make sure the required runtimedir is present
    RuntimeDirectory=pgbouncer
    RuntimeDirectoryMode=1775
    
    [Install]
    WantedBy=multi-user.target
Place it in /usr/lib/systemd/system/pgbouncer.service and run the following commands:

    sudo systemctl start pgbouncer.service
    sudo systemctl enable pgbouncer.service