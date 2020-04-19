|	SDNController	|	SDNController::Floodlight	|	SDNController::POX	|	SDNController::Ryu	|	SDNController::ONOS	|	SDNController::OpenDaylight	|
|	---	|	---	|	---	|	---	|	---	|	---	|
|	run(self, SDNControllerSetup):	|	java -jar floodlight.jar	|	pox.py [params]	|	/bin/ryu-manager [params]	|	onos-service start	|	./bin/karaf	|
|	showSDNControllerGui(self):	|	http://localhost:8080/ui/index.html	|	http://localhost:8000/	|	http://localhost:8080/	|	http://localhost:8181/onos/ui/	|	http://localhost:8181/index.html, http://localhost:9000/	|
|	addFlow(self, data):	|	restCall('/wm/staticentrypusher/json', data, 'POST')	|	restCall('/OF/', {"method": "set_table", "params":{}, "id": 0}, 'POST')	|	restCall('/stats/flowentry/add', data, 'POST')	|	restCall('/onos/v1/flows?appId=666', data, 'POST')	|	restCall('/restconf/config/opendaylight-inventory:nodes/node/{device}/table/{tableId}/flow/{flowId}', data, 'PUT')	|
|	deleteFlow(self, data):	|	restCall('/wm/staticentrypusher/json', data, 'DELETE')	|	-	|	restCall('/stats/flowentry/delete', data, 'POST')	|	restCall('/onos/v1/flows/{device}/{flow}', 'DELETE')	|	restCall('/restconf/config/opendaylight-inventory:nodes/node/{device}/table/{tableId}/flow/{flowId}', data, 'DELETE')	|
|	listFlowTable(self, device):	|	restCall('/wm/staticentrypusher/list/{device}/json', {}, 'GET')	|	restCall('/OF/pretty/', {"method": "get_flow_stats", "params": {"dpid": device}, "id": 0}, 'POST')	|	restCall('/stats/flow/{device}', {}, 'GET')	|	restCall('/onos/v1/flows/{device}', {}, 'GET')	|	restCall('/restconf/operational/opendaylight-inventory:nodes/node/{device}', {}, 'GET')	|
|	clearFlowTable(self, device):	|	restCall('/wm/staticentrypusher/clear/{device}/json', {}, 'GET')	|	-	|	restCall('/stats/flowentry/clear/{device}', {}, 'DELETE')	|	-	|	-	|
|	firewallStatus(self):	|	restCall('/wm/firewall/module/status/json', {}, 'GET')	|	-	|	-	|	-	|	-	|
|	firewallSetStatus(self, status):	|	restCall(/wm/firewall/module/enable/json,{},PUT), restCall(/wm/firewall/module/disable/json,{},PUT)	|	-	|	-	|	-	|	-	|
|	firewallAddRule(self, data):	|	restCall('/wm/firewall/rules/json', data, 'POST')	|	-	|	-	|	-	|	-	|
|	firewallDeleteRule(self, data):	|	restCall('/wm/firewall/rules/json', {'ruleid': data}, 'DELETE')	|	-	|	-	|	-	|	-	|
|	firewallClearRules(self):	|	restCall('/wm/firewall/rules/json', {'ruleid': rule['ruleid']}, 'DELETE')	|	-	|	-	|	-	|	-	|
|	firewallListRules(self):	|	restCall('/wm/firewall/rules/json', {}, 'GET')	|	-	|	-	|	-	|	-	|
|	Dokumentace	|	https://floodlight.atlassian.net/wiki/spaces/floodlightcontroller/pages/1343539/Floodlight+REST+API	|	https://noxrepo.github.io/pox-doc/html/	|	https://ryu.readthedocs.io/en/latest/app/ofctl_rest.html	|	https://wiki.onosproject.org/display/ONOS/Appendix+B%3A+REST+API, http://localhost:8181/onos/v1/docs/	|	http://localhost:8181/index.html#/yangui/index	|
