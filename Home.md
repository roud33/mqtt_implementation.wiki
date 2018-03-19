[1. [AWS] TLS Encryption](#tls_encryption)

[2. [BB] nodeJS simple client configuration](#bb_nodejs_client)

[3. [BB] Bridge configuration](#bb_bridge_configuration)

[4. [AWS] Bridge configuration](#aws_bridge_configuration)

[5. [AWS] InfluxDB configuration](#influxdb_configuration)

[5. [AWS] Telegraf configuration](#telegraf_configuration)

[6. [AWS] Grafana configuration](#grafana_configuration)




# TLS_Encryption

## Server 

1. Generate a server key.

`` openssl genrsa -des3 -out server.key 2048 ``

_( :zap: remove the -des3 to proceed without encryption/password)_

2. Generate a certificate signing request to send to the CA.

`openssl req -out server.csr -key server.key -new`

_:warning:**Common Name**:warning: must be identical to host name. _(ex : ec2-34-245-xxx-xxx-eu-west-1.compute.amazonaws.com__

## Certificate Authority

Generate a certificate authority certificate and key

`openssl req -new -x509 -days 1826  -extensions v3_ca -keyout ca.key -out ca.crt`

_:warning:**Common Name**:warning: must be different to the one used previously (host name). _(ex : Ca_cert)__

## Signing 

Send the CSR to the CA, or sign it with your CA key:

`openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -days 1826 `

## Sources 

* http://www.linux-france.org/prj/edu/archinet/systeme/ch24s03.html

* https://mosquitto.org/man/mosquitto-tls-7.html

* http://www.steves-internet-guide.com/mosquitto-tls/


# BB_nodeJS_Client

```
var mqtt = require('mqtt')
var moment = require('moment')

var client = mqtt.connect({ host: 'localhost', port: 1883 })

client.on('connect', function () {
  setInterval(function () {
      var string = "measurementX value=" + String (Math.floor(Math.random() * 36) + 20) + " " + String (moment().format("x")*1000000)
      client.publish("alpha2/temp", string , { qos : 1, retain: true });
      console.log("sent : " + string)
    }, 5000)
  });
```
**Parameters :**

MQTT : 
* **Quality of Service - QoS** must be set to **1**
* **retain flag** to **true**

InfluxDB : 
* **Specific format for insertion:** 
`measurement>[,<tag_key>=<tag_value>[,<tag_key>=<tag_value>]] <field_key>=<field_value>[,<field_key>=<field_value>] [<timestamp>]` ---->>> We used `measurementX value=Y timestamp`
* :warning: Timestamp must be in **Unix nanosecond timestamp**

## Sources 

https://docs.influxdata.com/influxdb/v1.5/write_protocols/line_protocol_reference/

https://github.com/mqttjs/MQTT.js

# BB_bridge_configuration

Bridge is running on Eclipse Mosquitto.

Edit the mosquitto conf file after installing the client:

`sudo vi /etc/mosquitto/mosquitto.conf`

```
pid_file /var/run/mosquitto.pid

persistence true
persistence_location /var/lib/mosquitto/

include_dir /etc/mosquitto/conf.d

connection AWS

topic # both 1
address ec2-34-XXX-XXX-XXX.eu-west-1.compute.amazonaws.com:8883
bridge_cafile /home/ca.crt
```

After editing, you will need to stop & restart mosquitto.

You can use the following command:

`sudo service mosquitto restart`

Or kill the app manually & start it again:
`ps -ef`

`kill <mosquitto service number>`

`sudo mosquitto -v -c /etc/mosquitto/mosquitto.conf`

**Parameters :**

MQTT : 
* **Quality of Service - QoS** must be set to **1** via `topic # both 1`
* **persistence** to **true**

# AWS_bridge_configuration

Bridge is running on Eclipse Mosquitto.

Edit the mosquitto conf file after installing the client:

`sudo vi /etc/mosquitto/mosquitto.conf`

```
pid_file /var/run/mosquitto.pid

persistence true
persistence_location /var/lib/mosquitto/

include_dir /etc/mosquitto/conf.d

listener 8883
protocol mqtt
cafile /home/ubuntu/ca.crt
certfile /home/ubuntu/server.crt
keyfile /home/ubuntu/server.key
```
# influxdb_configuration

`CREATE DATABASE landale_db`

`CREATE USER landale_user WITH PASSWORD 'XXX'`

`GRANT ALL ON landale TO landale_user`

# telegraf_configuration

You must be granted with root access to generate a new telegraf.conf file:

`sudo su`

`sudo telegraf -sample-config -input-filter mqtt_consumer -output-filter influx.db > telegraf.conf`

(note to myself : this need to be checked again)

Then access the telegraf.conf file with the following command:

`sudo vi /etc/telegraf/telegraf.conf`

Then, configure the input:

```
                      SERVICE INPUT PLUGINS        
###############################################################################

# Read metrics from MQTT topic(s)
[[inputs.mqtt_consumer]]
  ## MQTT broker URLs to be used. The format should be scheme://host:port,
  ## schema can be tcp, ssl, or ws.
  servers = ["ssl://localhost:8883"]

  ## MQTT QoS, must be 0, 1, or 2
  qos = 1
  ## Connection timeout for initial connection in seconds
  connection_timeout = "30s"

  ## Topics to subscribe to
  topics = ["alpha2/temp"]

  # if true, messages that can't be delivered while the subscriber is offline
  # will be delivered when it comes back (such as on service restart).
  # NOTE: if true, client_id MUST be set
  persistent_session = false
  # If empty, a random client ID will be generated.
  client_id = ""

  ## username and password to connect MQTT server.
  # username = "telegraf"
  # password = "metricsmetricsmetricsmetrics"

  ## Optional SSL Config
  ssl_ca = "/home/ubuntu/ca.crt"
  ssl_cert = "/home/ubuntu/server.crt"
  ssl_key = "/home/ubuntu/server.key"
  ## Use SSL but skip chain & host verification
  insecure_skip_verify = true

  ## Data format to consume.
  ## Each data format has its own unique set of configuration options, read
  ## more about them here:
  ## https://github.com/influxdata/telegraf/blob/master/docs/DATA_FORMATS_INPUT.md
  data_format = "influx"
```

And for the output : 

```
                            OUTPUT PLUGINS                                   
###############################################################################

# Configuration for influxdb server to send metrics to
[[outputs.influxdb]]
  ## The full HTTP or UDP URL for your InfluxDB instance.
  ##
  ## Multiple urls can be specified as part of the same cluster,
  ## this means that only ONE of the urls will be written to each interval.
  # urls = ["udp://127.0.0.1:8089"] # UDP endpoint example
  urls = ["http://127.0.0.1:8086"] # required
  ## The target database for metrics (telegraf will create it if not exists).
  database = "landale_db" # required

  ## Name of existing retention policy to write to.  Empty string writes to
  ## the default retention policy.
  retention_policy = ""
  ## Write consistency (clusters only), can be: "any", "one", "quorum", "all"
  write_consistency = "any"

  ## Write timeout (for the InfluxDB client), formatted as a string.
  ## If not provided, will default to 5s. 0s means no timeout (not recommended).
  timeout = "5s"
  username = "landale_user"
  password = "xxx"

```
