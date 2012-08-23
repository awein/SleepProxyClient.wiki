This page describes the DNS Update Request used to register services with a Sleep Proxy Server.

# DNS Dynamic update request
The request consists of:
  - host info update records 
  - multiple update records per service
  - an OPT record (EDNS0 option)

## Update records
The described TTL values have been observed with two MacBook Pro's and may be different by using other devices.

### Host info records
The following records are present once per ip (IPv4 + IPv6):

| Record type | Name | Value | TTL |
|-------------|------|-------|-----|
| PTR | ReverseDNS IP | Domain name: hostname.local | 120 |
| A / AAAA | hostname.local | Addr: IP | 120 |
| TXT | hostname._device-info._tcp.local. | <code>model=</code>device name | 4500 |

### Service records

The following records are present once per service:

| Record type | Name | Value | TTL |
|-------------|------|-------|-----|
| PTR | <code>_services._dns-sd._udp.local</code> | _service._protocol.local | 4500 |
| PTR | _service._protocol.local | hostname._service._protocol.local | 4500 |
| TXT | hostname._service._protocol.local | The services TXT-Values (separated by whitespace) | 4500 | 
| SRV | hostname._service._protocol.local | priority: 0, weight: 0, port: the services port, target: hostname.local | 120 |


## OPT record

The OPT record contains two EDNS0 options:

| EDNS option code | Name | Value | Specification |
|------------------|------|-------|---------------|
| 2 | DNS Update Lease | 7200 | http://files.dns-sd.org/draft-sekar-dns-ul.txt |
| 4 | EDNS Owner Option | HW-Address | http://tools.ietf.org/id/draft-cheshire-edns0-owner-option-00.txt |


# Dynamic update response

The reply code is set to 0 (no error).
In addition the response contains an DNS Update Lease EDNS0 option which contains the actually granted lease time.

# TTL/Lease time values
TODO
