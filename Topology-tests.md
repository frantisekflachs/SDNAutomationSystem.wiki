# Topology tests overview

Usage example in the topology template:

    TopologyTests:
      - nc_tcp_2 5 10.0.0.100 10.0.0.101 10.0.0.1 True
      - ping 1 10.0.0.1 10.0.0.2 True

## Virtual network tests
|	Network test	|	Test parameters	|
|	---	|	---	|
|	ping	|	[repeat_count] [source_IP] [destinations_IP] [active]	|
|	ping_2	|	[repeat_count] [source_IP] [destinations_IP] [hop_IP] [active]	|
|	nc_tcp_2	|	[wait] [client_IP] [server_IP] [hop_IP] [active]	|
|	nc_udp_2	|	[wait] [client_IP] [server_IP] [hop_IP] [active]	|
|	wget	|	[source_IP] [destinations_IP] [active]	|
| ovs_rule | [switch_name] [openflow_version] [match_openflow_rule_part] [active] |

## SDN Controller tests
|	Controller test	|	Test parameters	|
|	---	|	---	|
|	acl_rule	|	[test_params (key values key valeu...] [active]	|
|	fw_rule	|	[test_params (key values key valeu...] [active]	|
|	fw_status	|	[test_params (key values key valeu...] [active]	|
