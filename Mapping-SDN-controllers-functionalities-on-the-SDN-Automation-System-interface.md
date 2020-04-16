|	SDNController::Floodlight	|	SDNController::POX	|	SDNController::Ryu	|	SDNController::ONOS	|	SDNController::OpenDaylight	|
|	---	|	---	|	---	|	---	|	---	|
|	java -jar floodlight.jar	|	pox.py [params]	|	/bin/ryu-manager [params]	|	onos-service start	|	./bin/karaf	|
|	http://localhost:8080/ui/index.html	|	http://localhost:8000/	|	http://localhost:8080/	|	http://localhost:8181/onos/ui/	|	http://localhost:8181/index.html, http://localhost:9000/	|
|	restCall('/wm/staticentrypusher/json', data, 'POST')	|	restCall('/OF/', {"method": "set_table", "params":{}, "id": 0}, 'POST')	|	restCall('/stats/flowentry/add', data, 'POST')	|	restCall('/onos/v1/flows?appId=666', data, 'POST')	|		|
|	restCall('/wm/staticentrypusher/json', data, 'DELETE')	|	-	|	restCall('/stats/flowentry/delete', data, 'POST')	|	restCall('/onos/v1/flows/{device}/{flow}', 'DELETE')	|		|
|	restCall('/wm/staticentrypusher/list/{device}/json', {}, 'GET')	|	restCall('/OF/pretty/', {"method": "get_flow_stats", "params": {"dpid": device}, "id": 0}, 'POST')	|	restCall('/stats/flow/{device}', {}, 'GET')	|	restCall('/onos/v1/flows/{device}', {}, 'GET')	|		|
|	restCall('/wm/staticentrypusher/clear/{device}/json', {}, 'GET')	|	-	|	restCall('/stats/flowentry/clear/{device}', {}, 'DELETE')	|	-	|		|
|	restCall('/wm/firewall/module/status/json', {}, 'GET')	|	-	|	-	|	-	|	-	|
|	restCall(/wm/firewall/module/enable/json,{},PUT), restCall(/wm/firewall/module/disable/json,{},PUT)	|	-	|	-	|	-	|	-	|
|	restCall('/wm/firewall/rules/json', data, 'POST')	|	-	|	-	|	-	|	-	|
|	restCall('/wm/firewall/rules/json', {'ruleid': data}, 'DELETE')	|	-	|	-	|	-	|	-	|
|	restCall('/wm/firewall/rules/json', {'ruleid': rule['ruleid']}, 'DELETE')	|	-	|	-	|	-	|	-	|
|	restCall('/wm/firewall/rules/json', {}, 'GET')	|	-	|	-	|	-	|	-	|
|	https://floodlight.atlassian.net/wiki/spaces/floodlightcontroller/pages/1343539/Floodlight+REST+API	|	https://noxrepo.github.io/pox-doc/html/	|	https://ryu.readthedocs.io/en/latest/app/ofctl_rest.html	|	https://wiki.onosproject.org/display/ONOS/Appendix+B%3A+REST+API	|	http://localhost:8181/index.html#/yangui/index	|
