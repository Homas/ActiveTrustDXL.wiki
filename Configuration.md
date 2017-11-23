# Configuration
`activetrustlookup.config` and `dxlclient.config` must be updated before running the service.

`activetrustlookup.config`
```
###############################################################################
## ActiveTrust Dossier and TIDE Lookup Service settings
###############################################################################

[General]
#ActiveTrust API Key is required
apikey=ActiveTrust_API_Key

tide_format=json
tide_max_rec=100

###############################################################################
## Settings for thread pools
###############################################################################

[MessageCallbackPool]

# The queue size for invoking DXL message callbacks
# (optional, defaults to 1000)
;queueSize=1000

# The number of threads available to invoke DXL message callbacks
# (optional, defaults to 10)
;threadCount=10

[IncomingMessagePool]

# The queue size for incoming DXL messages
# (optional, defaults to 1000)
;queueSize=1000

# The number of threads available to handle incoming DXL messages
# (optional, defaults to 10)
;threadCount=10
```

`dxlclient.config`
```
[Certs]
BrokerCertChain=<path-to-cabundle>
CertFile=<path-to-dxlcert>
PrivateKey=<path-to-dxlprivatekey>

[Brokers]
unique_broker_id_1=broker_id_1;broker_port_1;broker_hostname_1;broker_ip_1
unique_broker_id_2=broker_id_2;broker_port_2;broker_hostname_2;broker_ip_2
```