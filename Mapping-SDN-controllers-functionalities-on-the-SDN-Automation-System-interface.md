|	SDNAutomationSystem::SDNController	|	SDNController::Floodlight	|	SDNController::POX	|	SDNController::Ryu	|
|	---	|	---	|	---	|	---	|
|	run(self, SDNControllerSetup):	|	java -jar floodlight.jar	|	pox.py [params]	|	ryu-manager [params]	|
|	showSDNControllerGui(self):	|	http://localhost:8080/ui/index.html	|	http://localhost:8000/	|	http://localhost:8080/	|
|	addFlow(self, data):	|	restCall('/wm/staticentrypusher/json', data, 'POST')	|	restCall('/OF/', {"method": "set_table", "params":{}, "id": 0}, 'POST')	|	restCall('/stats/flowentry/add', data, 'POST')	|
|	deleteFlow(self, data):	|	restCall('/wm/staticentrypusher/json', data, 'DELETE')	|	-	|	restCall('/stats/flowentry/delete', data, 'POST')	|
|	listFlowTable(self, device):	|	restCall('/wm/staticentrypusher/list/{device}/json', {}, 'GET')	|	restCall('/OF/pretty/', {"method": "get_flow_stats", "params": {"dpid": device}, "id": 0}, 'POST')	|	restCall('/stats/flow/{device}', {}, 'GET')	|
|	clearFlowTable(self, device):	|	restCall('/wm/staticentrypusher/clear/{device}/json', {}, 'GET')	|	-	|	restCall('/stats/flowentry/clear/{device}', {}, 'DELETE')	|
|	firewallStatus(self):	|	restCall('/wm/firewall/module/status/json', {}, 'GET')	|	-	|	-	|
|	firewallSetStatus(self, status):	|	"restCall(/wm/firewall/module/enable/json,{},PUT)
restCall(/wm/firewall/module/disable/json,{},PUT)"	|	-	|	-	|
|	firewallAddRule(self, data):	|	restCall('/wm/firewall/rules/json', data, 'POST')	|	-	|	-	|
|	firewallDeleteRule(self, data):	|	restCall('/wm/firewall/rules/json', {'ruleid': data}, 'DELETE')	|	-	|	-	|
|	firewallClearRules(self):	|	restCall('/wm/firewall/rules/json', {'ruleid': rule['ruleid']}, 'DELETE')	|	-	|	-	|
|	firewallListRules(self):	|	restCall('/wm/firewall/rules/json', {}, 'GET')	|	-	|	-	|
|	Dokumentace	|	https://floodlight.atlassian.net/wiki/spaces/floodlightcontroller/pages/1343539/Floodlight+REST+API	|	https://noxrepo.github.io/pox-doc/html/	|	https://ryu.readthedocs.io/en/latest/app/ofctl_rest.html	|
