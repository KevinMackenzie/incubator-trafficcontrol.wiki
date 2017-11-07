# /api/1.2/servers/ (is this an acceptable base for the route?)
## GET /api/1.2/servers/{host-name}/config_diffs.json
Retrieves the configuration differences between the database in Traffic Ops and on the disk for all configuration files on a server

Authentication Required: ???

Role(s) Required: ???
### Request Route Parameters
`host-name`: required. The host name of the server.

## PUT /api/1.2/servers/{host-name}/{cfg-file-name}
Updates or adds the configuration differences between the database in Traffic Ops and on the disk for a single configuration file on a server

Authentication Required: Yes

Role(s) Required: ???
### Request Route Parameters
`host-name`: required.  The host name of the server.

`cfg-file-name`: required.  The name of the configuration file to store the differences of.