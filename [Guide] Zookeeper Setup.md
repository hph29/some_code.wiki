## Zookeeper Setup

1. Download the most recent stable version of Apache Zookeeper from [HERE](http://www.apache.org/dyn/closer.cgi/zookeeper/)  
2. Extract tar file using `gzip -dc <PACKAGE> | tar -xvzf -` 
3. Go to `conf` folder and make a copy of `zoo_sample.cfg` rename it to `zoo.cfg`  
4. Edit zoo.cfg to have following lines:  
          _tickTime=2000_  
          _initLimit=10_  
          _syncLimit=5_  
          _dataDir=[DATA_STORAGE_LOCATION]_  
          _clientPort=2181_  
          _server.1=[NODE_1_IP]:2888:3888_  
          _server.2=[NODE_2_IP]:2888:3888_  
          _server.3=[NODE_3_IP]:2888:3888_  
5. Distinguish nodes by creating IDs at zookeeper data root directory:  
 `echo 1 > [DATA_STORAGE_LOCATION]/myid` for NODE_1,  
 `echo 2 > [DATA_STORAGE_LOCATION]/myid` for NODE_2,  
 `echo 3 > [DATA_STORAGE_LOCATION]/myid` for NODE_3  
6. Run Apache Zookeeper for all nodes: `cd <ZOOKEEPER_HOME>/bin && ./zkServer.sh start`, doing this way can have log file named 'zookeeper.out' located in the bin folder
7. Log is located at zookeeper.log at Zookeeper folder, check log to see if it is working properly

## Nifi

1. Download the most recent stable version of Apache Nifi from [HERE](https://nifi.apache.org/download.html)  
2. Extract tar file using `gzip -dc <PACKAGE> | tar -xvzf -`  
3. Configure nifi.properties on all three nodes to following:  
_nifi.remote.input.host=[Node_IP]_  
_nifi.remote.input.socket.port=[Unused_Port]_  
_nifi.web.http.host=[Node_IP]_  
_nifi.web.http.port=[Unused_Port]_  
_nifi.cluster.is.node=true_  
_nifi.cluster.node.address=[Node_IP]_  
_nifi.cluster.node.protocol.port=[Unused_Port]_  
_nifi.cluster.flow.election.max.wait.time=1 mins_  
_nifi.zookeeper.connect.string=[Node1_IP]:[ZookeeperQuorum],[Node2_IP]:[ZookeeperQuorum],[Node3_IP]:[ZookeeperQuorum]_  
4. Start Nifi and monitor the logs using $NIFI_HOME/bin/nifi.sh start && tail -f $NIFI_HOME/log/nifi-app.log  
(Make sure Apache Zookeeper is running at background before running cluster Nifi)
5. Access Nifi UI from http://[Node_IP]:[nifi.web.http.port]/nifi

1. Download nifi-toolkit from [HERE](https://www.apache.org/dyn/closer.lua?path=/nifi/1.1.2/nifi-toolkit-1.1.2-bin.tar.gz) 
3. Extract tar file using `tar -xvzf nifi-toolkit-1.1.2-bin.tar.gz`
4. Create a temp folder for storing certificate and cd into that folder
5. Run command  
 `./bin/tls-toolkit.sh standalone -n NODE1_HOSTNAME,NODE2_HOSTNAME,NODE3_HOSTNAME -K PASSWORD -P PASSWORD -S PASSWORD`  
6. Upload keystore.jks and truststore.jks to nifi conf folder corresponding edge node  
 `cd NODE1_HOSTNAME && scp keystore.jks truststore.jks SERVICE_ID@NODE1_HOSTNAME:NIFI_HOME/conf/`    
 `cd NODE2_HOSTNAME && scp keystore.jks truststore.jks SERVICE_ID@NODE2_HOSTNAME:NIFI_HOME/conf/`  
 `cd NODE3_HOSTNAME && scp keystore.jks truststore.jks SERVICE_ID@NODE3_HOSTNAME:NIFI_HOME/conf/`
7. Modify nifi.properties in each node as follows:  
  
 `nifi.remote.input.host=HOSTNAME  `  
 `nifi.remote.input.secure=true  `  
    
 `nifi.web.http.host=  `  
 `nifi.web.http.port=  `  
 `nifi.web.https.host=HOSTNAME  `  
 `nifi.web.https.port=8443  `  
     
 `nifi.security.keystore=./conf/keystore.jks  `  
 `nifi.security.keystoreType=jks   `  
 `nifi.security.keystorePasswd=PASSWORD  `  
 `nifi.security.keyPasswd=PASSWORD   `  
 `nifi.security.truststore=./conf/truststore.jks   `  
 `nifi.security.truststoreType=jks  `  
 `nifi.security.truststorePasswd=PASSWORD   `  
 `nifi.security.needClientAuth=true  `  
 `nifi.security.user.login.identity.provider=kerberos-provider  `  
    
 `nifi.cluster.protocol.is.secure=true      `  
    
 `nifi.cluster.node.address=HOSTNAME`  
    
 `nifi.kerberos.spnego.principal=SERVICE_ID    `  
 `nifi.kerberos.spnego.keytab.location=KEYTAB_PATH    `  

8. Modify authorizers.xml in each node to:  
` \<property name="Initial Admin Identity">SERVICE_ID@RBC_DOMIN\</property>  `  
 `\<property name="Node Identity 1">CN=NODE1_HOSTNAME, OU=NIFI\</property>  `  
 `\<property name="Node Identity 2">CN=NODE2_HOSTNAME, OU=NIFI\</property>  `  
 `\<property name="Node Identity 3">CN=NODE3_HOSTNAME, OU=NIFI\</property>  `  
  
9. Modify login-identity-providers.xml in each node to:  
    `\<provider>  `  
        `\<identifier>kerberos-provider\</identifier>  `  
        `\<class>org.apache.nifi.kerberos.KerberosProvider\</class>  `  
        `\<property name="Default Realm">RBC_DOMAIN\</property>  `  
        `\<property name="Authentication Expiration">12 hours\</property>  `  
    `\</provider> `    

10. Restart nifi and enjoy :)

Notes: Since site-to-site communication has been secured, we need to change policies for input port in order to make RPGs work