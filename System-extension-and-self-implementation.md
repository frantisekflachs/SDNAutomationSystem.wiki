# New excerice
Any assignment can be created that will simulate issues related to both classic networks, where the switches work with the control and data layer, as well as with switches communicating with the SDN controller.


***

## Topology template
Default topology template. This template is loaded in the topology template management window after pressing the Default template button. At the same time, this template can be used to create a new topology by inserting code into a newly created file with the .yaml extension. If the file containing the topology template is located in the `/SDNAutomationSystem/topology_templates_config/` directory, the template will be automatically tagged the next time the system is started.

    ### Topology DESCRIPTION ###
    topologyDescription:
    topologyAuthor:
    topologyVersion:
    topolofyOFVersion:
    
    ### TOPOLOGY SETUP
    topologyTests:
    
    ### VIRTUAL NETWORK SETUP
    networkTemplate:
    
    # Mininet switches
    networkSetup:
    
    ### SDN CONTROLLERS SETUP
    Floodlight:
    
    Onos:
    
    Opedaylight:
    
    Pox:
    
    Ryu:
    
    # SDN CONTROLLERS POST CONFIGURATION
    sdnControllersPostConfig:

## Virtual network
Next is a template for creating a new virtual network. At the same time, this template can be used to create a new virtual network by inserting the source code into a newly created file with extensions. If the file containing the virtual network template is located in the `/SDNAutomationSystem/network_templates/` directory, it can be referenced from the topology template.

    from mininet.topo import Topo
    
    class MyNetwork(Topo):
    
        def build(self):
    
            # here define hosts, switches, links and controllers
            
            # example:
            
            # host1 = self.addHost('h1')
            # switch1 = self.addSwitch('s1')
            # self.addLink(host1, switch1)
            
    topos = {'mynetwork': (lambda: MyNetwork())}

## Topology tests
Next are defined templates for creating tests for practical assignments. Test virtual networks are based on testing primarily network functionalities that are enabled/disabled as a result of configuring the SDN controller or network devices. SDN Controller tests are based on checking the configurations of the SDN Controller itself. To create new tests, it is necessary to use these templates, where each of them implements an abstract class defined by the system model. For SDN controller tests, this is the `SDNControllerTest` class. 

    from topology_tests.controller_tests.sdn_controller_test import SDNControllerTest


    class MyTest(SDNControllerTest):
    
        def execute(self, params):
            try:
                # test code here
                return True
            except:
                return False

For virtual network tests, this is the abstract `NetworkTest` class.

    from topology_tests.network_tests.network_test import NetworkTest
    
    
    class MyTest(NetworkTest):
    
        def execute(self, params):
            try:
                # test code here
                return True
            except:
                return False

To start using the test, it must be placed in the correct directory.
`Virtual Network: /SDNAutomationSystem/topology_tests/network_tests/`
`SDN Controller: /SDNAutomationSystem/topology_tests/controller_tests/`

The last necessary step is to add a reference to the newly implemented test under which the test will be referenced from the template to the test list in the `TestExecutor` class in the `test_executor.py` file. This is the mapping of the test name to the class in which the test is defined.

    from topology_tests.network_tests.my_test import MyTest1
    from topology_tests.controller_tests.sdn_controller_test import MyTest2
    
    
    class TestExecutor:
    
        def __init__(self, SDNController):
            ...
            self.implementedTests = {
                ...
                'my_test1': MyTest1(),
                'my_test2': MyTest2()
            }
            ...

## Post configuration
In the topology template, it is possible to define a link to the configuration script that runs and starts the topology. The post configuration script can be defined as follows: `sdnControllersPostConfig: "topologyXPostConfig"`. The scripts are located in the `post_configurations` directory. After selecting the SDN controller in the GUI and pressing the button to start the topology or start the controller, the selected SDN controller is turned on. Then the post configuration script is executed. The script tries to connect to the controller using the REST API and check its functionality. An example for a post configuration script might be to enable some of the controller's functionality, or insert OpenFlow streams for a specific network device.

    from time import sleep
    
    from sdn_controllers.opendaylight import Opendaylight
    from sdn_controllers.floodlight import Floodlight
    from sdn_controllers.onos import Onos
    from sdn_controllers.pox import Pox
    from sdn_controllers.ryu import Ryu
    
    
    class PostConfigTemplate:
        """Topology post configuration template"""
    
        def execute(self, sdnc):
            """Execute post configuration"""
    
            try:
                # try 5 times to get state of SDN Controller,
                #if not running or responding, return False
                for i in range(0, 5):
    
                    if not sdnc.isRunning():
                        print(i)
                        if i == 5:
                            print('Controller ' + str(sdnc) + ' is not responding.')
                            return False
                        sleep(0.5)
                        continue
    
                print('Configuring Post Config for ' + str(sdnc))
    
                # loaded controller is Floodlight
                if isinstance(sdnc, Floodlight):
                    # print('Floodlight')
                    ret = self.floodlightConfig(sdnc)
    
                # loaded controller is Onos
                elif isinstance(sdnc, Onos):
                    ret = self.onosConfig(sdnc)
    
                # loaded controller is Opendaylight
                elif isinstance(sdnc, Opendaylight):
                    ret = self.opendaylightConfig(sdnc)
    
                # loaded controller is Pox
                elif isinstance(sdnc, Pox):
                    ret = self.poxConfig(sdnc)
    
                # loaded controller is Ryu
                elif isinstance(sdnc, Ryu):
                    ret = self.ryuConfig(sdnc)
    
                return ret
    
            except Exception as e:
                print("Something went wrong " + str(e))
                return False
    
        def floodlightConfig(self, sdnc):
            """Configuring Floodlight controller after started for this example"""
    
            try:
                # DO SOME POST CONFIG
                return True
            except Exception as e:
                print("Something went wrong " + str(e))
                return False
    
        def onosConfig(self):
            """Configuring Onos controller after started for this example"""
    
            try:
                # DO SOME POST CONFIG
                return True
            except Exception as e:
                print("Something went wrong " + str(e))
                return False
    
        def opendaylightConfig(self):
            """Configuring OpenDaylight controller after started for this example"""
    
            try:
                # DO SOME POST CONFIG
                return True
            except Exception as e:
                print("Something went wrong " + str(e))
                return False
    
        def poxConfig(self):
            """Configuring Pox controller after started for this example"""
    
            try:
                # DO SOME POST CONFIG
                return True
            except Exception as e:
                print("Something went wrong " + str(e))
                return False
    
        def ryuConfig(self):
            """Configuring Ryu controller after started for this example"""
    
            try:
                # DO SOME POST CONFIG
                return True
            except Exception as e:
                print("Something went wrong " + str(e))
                return False


***

# Addition of SDN controller
The example shows how to implement the interface for the newly implemented SDN controller. You must use the abstract `SDNController` class. The interfaces for SDN controllers are located in the `/SDNAutomationSystem/sdn_controllers/` directory.

    from sdn_controllers.sdnController import SDNController


    class MySDNController(SDNController):

        def run(self, SDNControllerSetup):

        def showSDNControllerGui(self):

        def addFlow(self, data):

        def deleteFlow(self, data):

        def listFlowTable(self, device):

        def clearFlowTable(self, device):
    
        ...

The last step is to add a new controller to the list of implemented SDN controllers in `config.py`, as shown below.

    from sdn_controllers.my_sdn_controller import MySDNController
    
    ...
    
    implementedSDNControllers = {
        ...
        'MySDNController': MySDNController
    }
        ...

