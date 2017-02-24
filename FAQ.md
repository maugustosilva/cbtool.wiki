# Categories <a name="cat"/>

## Conceptual <a name="cq"/>

CQ1. [What are the differences between a _Virtual Application_ (VApp) and a _Virtual Application Submitter_ (VAppS)?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq1)

CQ2. [The documentation refers to _Virtual Application_ (VApp) and a _Virtual Application Submitter_ (VAppS), but on CBTOOL's CLI, messages and commands keep referring to _Application Instance_ (AI) and _Application Instance Deployment Request Submitter_ (AIDRS).](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq2)

CQ3. [I understand that there are in fact **two** ways to alter an attribute on an _Object_: (a) by changing my private cloud configuration file or (b) by issuing ```cldalter```, ```rolealter```, ```typealter``` and ```patternalter``` commands on the CLI. That is a tiny bit confusing. Are there any guidelines on when to use (a) or (b)?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq3)

CQ4. [I want to deploy a single VM or single _Virtual Application_ with different parameters (i.e., I don't want to alter the parameters for **all** subsequent VMs or _VApps_, but for the **one**). How can I do that?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq4)

CQ5. [In the configuration file, each cloud has two attributes relating to SSH keys (e.g., OSK_KEY_NAME and OSK_SSH_KEY_NAME for OpenStack). This seems confusing. What exactly are these?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq5)

## Setup <a name="sq"/>

SQ1. [What do I need in order to start using CBTOOL?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq1)

SQ2. [What is my "private" cloud configuration file? Where is it located?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2)

SQ3. [I have an external Redis/MongoDB node (or set of nodes) that I would like to use as _Object Store_/_Metric Store_ for CBTOOL. Which configurations do I need to change to "point" CBTOOL to these?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq3)

SQ4. [Do you have any sizing guidelines for the CBTOOL orchestrator node?]
(https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq4)

SQ5. [Can I run multiple instances of CBTOOL on the same orchestrator node?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq5)

SQ6. [I want to run the CBTOOL orchestrator node outside the cloud/I want to run a single large CBTOOL orchestrator node that benchmarks multiple clouds. How should I configure CBTOOL?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq6)

## Use <a name="uq"/>

UQ1. [What is the difference between ```--soft_reset``` and ```--hard_reset``` ?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-uq1)

UQ2. [I just want the instantiate VMs, but don't want them to run any application. I just want to see the cloud's provisioning performance with "zero application load". Can I do that with CBTOOL?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-uq2)

UQ3. [How can I quickly check the number of VMs failed/deployed?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-uq3)

UQ4. [I have a VM image that was configured to run a certain application with a username different than the username that is indicated on the VM role template. Is there a way for me to specify a per-_Virtual Application_-type login for each VM "role"?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-uq4)

UQ5. [Can I extract collected performance data directly from the _Metric Store_?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-uq5)

UQ6. [How can I experiment with VM image capture on a cloud?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-uq6)

UQ7. [I know that CBTOOL keeps polling the cloud in order to determine when VMs become "active" (i.e., the instance started the booting process). How can I control the polling frequency?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-uq7)

UQ8. [How can I control the operation (e.g., vmattach) parallelism in CBTOOL?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-uq8)

UQ9. [How can I debug vmattach errors in the post-instance start phase?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-uq9)

## Development <a name="dq"/>
DQ1. [I want to add a new Cloud Adapter for CBTOOL, and I verified that this new Cloud Model is fully supported by LibCloud (https://libcloud.apache.org/). How should I proceed?]
(https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-dq1)

DQ2. [I want to add a new Cloud Adapter for CBTOOL, and I **cannot** use LibCloud (https://libcloud.apache.org/). How should I proceed?]
(https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-dq2)

DQ3. [I am creating a new _Virtual Application_ (VApp) type for CBTOOL. How can I debug my  application-specific "setup" configuration scripts?]
(https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-dq3)

## Workloads <a name="wq"/>

WQ1. [I see that CBTOOL can run a variety of different benchmarks/workloads. Will CBTOOL install these applications (e.g., Hadoop, MySQL, DB2, WebSphere) on the VMs automatically for me?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-wq1)

WQ2. [I know that the _Virtual Application Submitters_ can continuously deploy _Virtual Applications_ with a certain arrival rate. What I want is to deploy a bunch of _Virtual Applications_ **at once** (i.e., "bulk arrival"). Can I do that with CBTOOL?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-wq2)

WQ3. [Can I use CBTOOL to just deploy a _Virtual Application_, without generating load after it is started?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-wq3)

WQ4. [I have a _Virtual Application Submitter_ (VAppS) (_Application Instance Deployment Request Submitter_ (AIDRS)) and just want to have it immediately stopping the deployment of new _Virtual Application_ instances, while still removing the ones already created, once their lifetime expires. How can I do it?] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-wq4)

WQ5. [Can I set SLA targets for _Virtual Application_ provisioning time and performance?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-wq5)

WQ6. [Can I "scale-out" (i.e., increase the number of VMs) an already deployed _Virtual Application_ instance?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-wq6)

WQ7. [Can I attach data volumes to individual VM instances while deploying _Virtual Applications_?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-wq7)

WQ8. [Can I deploy a VM to act as load balancer between two application tiers in a given _Virtual Application_ instance?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-wq8)

## Cloud-Specific

### OpenStack <a name="csoskq"/>

CSOSKQ1. [Can CBTOOL's OpenStack cloud adapter be used to instantiate VMs on RackSpace?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-csoskq1)

CSOSKQ2. [Can I use CBTOOL with OpenStack's Nova "Fake Driver"?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-csoskq2)  

CSOKQ3. [When using CBTOOL with the OpenStack Cloud Adapter, can I instruct it to create each new VM or _Virtual Application_ on its own tenant/network/subnet/router?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-csoskq3)

CSOKQ4. [Can I instruct CBTOOL to create instances which will "boot from (Cinder) volume"?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-csoskq4)

CSOKQ5. [I am running CBTOOL against an OpenStack cloud that does not have Cinder and/or Neutron Endpoint. How can I tell CBTOOL to not try to contact these Endpoint URLs?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-csoskq5)

CSOKQ6. [Do you support Keystone V3?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-csoskq6)

### Docker/Swarm (Parallel Docker Manager - PDM) <a name="cspdmq"/>

CSPDMQ1. [My Docker/Swarm cluster is configured in such a way that each newly created Docker instance gets an IP address that is directly reachable by nodes outside the cluster. I have no need to make the instance reachable through a port (by default, port 22 on the instance) exposed on the host. How can I tell CBTOOL to stop exposing the ports?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-csoskq1)

CSPDMQ2. [How can I expose additional ports from the instance through the host?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cspdmq2)

CSPDMQ3. [How can I expose additional, custom devices from the host to each Docker instance (such as GPUs)?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cspdmq3)

CSPDMQ4. [I see that, by default, images are being pulled directly from the ```ibmcb``` account on Docker Hub, and they are all Ubuntu-based. How can I change this?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cspdmq4)

### NoOp <a name="csnopq"/>

CSNOPQ1. [Can I use CBTOOL to deploy and run _Virtual Applications_ on bare-metal nodes, or even pre-deployed, already running VMs?](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-csnopq1)

***
***
***

## Conceptual

**CQ1**: <a name="cq1"/>What are the differences between a _Virtual Application_ (VApp) and a _Virtual Application Submitter_ (VAppS)?

CA1: You can deploy multiple instances of _Virtual Application_ (VApps) in "immediate" mode by typing the command ```aiattach <vapp type>``` on CBTOOL's CLI. It is useful if you want to deploy a fixed number _Virtual Applications_ and then collect data on the VApp's application performance. A VApp deployed explicitly will run until you remove it. _Virtual Application Submitters_ (VAppS), on other side, keep deploying _Virtual Applications_, running it for a specified time, and then removing it. Please take a look at the [CBTOOL Key Concepts] (https://github.com/maugustosilva/cbtool/wiki/DOC:-Key-Concepts-and-Objects) 

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#cq)

***

**CQ2**: <a name="cq2"/>The documentation refers to _Virtual Application_ (VApp) and a _Virtual Application Submitter_ (VAppS), but on CBTOOL's CLI, messages and commands keep referring to _Application Instance_ (AI) and _Application Instance Deployment Request Submitter_ (AIDRS).

CA2: For "historical" reasons, the code still uses the "old" nomenclature (it will be changed someday). For now, just keep in mind:

_Virtual Application_ (VApp) = _Application Instance_ (AI)

_Virtual Application Submitter_ (VAppS) = _Application Instance Deployment Request Submitter_ (AIDRS)

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#cq)

***

**CQ3**: <a name="cq3"/>Reading [here](https://github.com/maugustosilva/cbtool/wiki/DOC:-Key-Concepts-and-Objects) and [here](https://github.com/maugustosilva/cbtool/wiki/DOC:-Configuration-Objects), I understand that there are in fact **two** ways to alter an attribute on an _Object_: (a) by changing my private cloud configuration file or (b) by issuing ```cldalter```, ```rolealter```, ```typealter``` and ```patternalter``` commands on the CLI. That is a tiny bit confusing. Are there any guidelines on when to use (a) or (b)?

CA3: While **any** [_Object_](https://github.com/maugustosilva/cbtool/wiki/DOC:-Key-Concepts-and-Objects) could be changed by adding overriding attributes on your [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2), we believe that it is a "best practice" to alter any parameters on the [_Configuration (Global) Objects_](https://github.com/maugustosilva/cbtool/wiki/DOC:-Configuration-Objects) that refer to your particular environment in your [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2), but alter any parameter on objects that refer to any _VM_, _VApp_ or _VAppS_ directly on the CLI or API (i.e., directly on the _Object Store_). It means that any experiment trace file submitted to CBTOOL should explicitly include the command to alter these _Configuration Objects_, increasing the reproducibility of your experiment, should you send it to another person to be re-run. The following table summarizes it, with some examples:

<table align="center" font size="2">
  <tr>
    <th>Configuration Object</th>
    <th>Altering method</th>
    <th>Example</th>
    <th>Comment</th>
  </tr>
  <tr>
    <td>[OBJECTSTORE]</td>
    <td>private configuration file</td>
    <td><p>[OBJECTSTORE]</p><p>...</p><p>PORT = 10000</p><p>...</p></td>
    <td>Refers only to *your* specific environment</td>
  </tr>
  <tr>
    <td>[LOGSTORE]</td>
    <td>private configuration file</td>
    <td><p>[LOGSTORE]</p><p>...</p><p>VERBOSITY = 5</p><p>...</p></td>
    <td>Refers only to *your* specific environment</td>
  </tr>
  <tr>
    <td>[METRICSTORE]</td>
    <td>private configuration file</td>
    <td><p>[METRICSTORE]</p><p>...</p><p>DATABASE = mymetrics</p><p>...</p></td>
    <td>Refers only to *your* specific environment</td>
  </tr>
    <td>[SPACE]</td>
    <td>private configuration file</td>
    <td><p>[SPACE]</p><p>...</p><p>STORES_WORKING_DIR = /home/$MAIN_USERNAME/stores</p><p>...</p></td>
    <td>Refers only to *your* specific environment</td>
  </tr>
  <tr>
    <td>[TIME]</td>
    <td>private configuration file</td>
    <td><p>[TIME]</p><p>...</p><p>STORES_WORKING_DIR = /home/$MAIN_USERNAME/stores</p><p>...</p></td>
    <td>Refers only to *your* specific environment</td>
  </tr>
  <tr>
    <td>[VMC_DEFAULTS]</td>
    <td>private configuration file</td>
    <td><p>[VMC_DEFAULTS]</p><p>...</p><p>DISCOVER_HOSTS = $True</p><p>...</p></td>
    <td>Refers only to *your* specific environment</td>
  </tr>
  <tr>
    <td>[VM_DEFAULTS]</td>
    <td>CLI/API or experiment trace file</td>
    <td>cldalter vm_defaults run_generic_scripts=false</td>
    <td>Refers only to an specific experiment</td>
  </tr>
  <tr>
    <td>[VM_TEMPLATES]</td>
    <td>private configuration file (cloud-specific)</td>
    <td><p>[VM_TEMPLATES : OSK_CLOUDCONFIG]</p><p>...</p><p>HADOOPMASTER = size:m1.small, imageid1:cloudbench_root</p><p>...</p><p>[VM_TEMPLATES : EC2_CLOUDCONFIG]</p><p>...</p><p>HADOOPMASTER = size:m1.large, imageid1:ami-b3e44dda</p><p>...</p></td></td>
    <td>Refers only to *your* specific environment</td>
  </tr>
  <tr>
    <td>[AI_DEFAULTS]</td>
    <td>CLI/API or experiment trace file</td>
    <td>cldalter ai_defaults attach_parallelism=5</td>
    <td>Refers only to an specific experiment</td>
  </tr>
  <tr>
    <td>[AI_TEMPLATES]</td>
    <td>CLI/API or experiment trace file</td>
    <td>typealter daytrader db2_on_ramdisk=true</td>
    <td>Refers only to an specific experiment</td>
  </tr>
  <tr>
    <td>[AIDRS_DEFAULTS]</td>
    <td>CLI/API or experiment trace file</td>
    <td>cldalter aidrs_defaults daemon_parallelism=100</td>
    <td>Refers only to an specific experiment</td>
  </tr>
  <tr>
    <td>[AIDRS_TEMPLATES]</td>
    <td>CLI/API or experiment trace file</td>
    <td>patternalter simplenw iait=10</td>
    <td>Refers only to an specific experiment</td>
  </tr>
  </tr>
</table>

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#cq)

***

**CQ4**: <a name="cq4"/> I want to deploy a single _VM_ or single _Virtual Application_ with different parameters (i.e., I don't want to alter the parameters for **all** subsequent VMs or _VApps_, but for the **one**). How can I do that?

CA4: As [previously discussed](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq3) the value of a given parameter for an [_Object_](https://github.com/maugustosilva/cbtool/wiki/DOC:-Key-Concepts-and-Objects) (e.g., _VMs_, _VApps_) is read just once if defined on the [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2) (during the initial execution of CBTOOL with ```--soft_reset``` or ```--hard_reset``` parameters). If a particular parameter has to be changed after a reset, the only option is the use of the ```cldalter``` (or its _Object_-specific versions, ```rolealter``` for _VMs_, ```typealter``` for _VApp_s and ```patternalter``` for _VAppS_s) to change a parameter directly on the [_Object Store_](https://github.com/maugustosilva/cbtool/wiki/DOC:-Configuration-Objects). 

Both of these methods for parameter value change can become a problem if your experiment requires that "just the next _VApp" needs to be deployed with different parameters. To this end, you can dynamically override the parameters defined on the _Object Store_ with different values for a single _VM_ or _VApp_ deployment only.

For instance, if the objective is to deploy just a single _VM_, with the role ```tinyvm```, attached to a 10 GB volume mounted on the directory ```/my_data_dir```, there are specific parameters on the CLI commands or API calls that can be employed:

* CLI: ```vmattach tinyvm auto empty default none cloud_vv=10,data_dir=/my_data_dir``` (where the parameters ```auto empty default none``` are kept as defaults)
* API: ```apiconn.vmattach(<CLOUDNAME>, "tinyvm", temp_attr_list = "cloud_vv=10,data_dir=/my_data_dir")```

In case of the _Virtual Applications_, it is possible to alter parameters applicable to both the whole _VApp_ or to specific _VMs_ within a given _VApp_.
For instance, to deploy of _VApp_ of the ```open_daytrader``` type, with a load balancer, and with a 10 GB volume only for the _VM_ with role ```mysql```, the CLI and API invocations are described as follows:

* CLI: ```aiattach open_daytrader default default none none none load_balancer=true,mysql_cloud_vv=10,mysql_data_dir=/mysqldata``` (where the parameters ```default default none none none``` are kept as defaults).
* API: ```apiconn.appattach(<CLOUDNAME>, "open_daytrader", temp_attr_list = "load_balancer=true,mysql_cloud_vv=10,mysql_data_dir=/mysqldata")```

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#cq)

***

**CQ5**: <a name="cq5"/>In the [USER-DEFINED] section of many clouds (e.g., OpenStack, Amazon EC2) there are two attributes relating to SSH keys (e.g., OSK_KEY_NAME and OSK_SSH_KEY_NAME for OpenStack). This seems confusing. What exactly are these?

CA5: **UPDATE: CBTOOL can now automatically create SSH keys. A typical user will not have to deal with these complexities anymore.**

Let's use OpenStack (OSK) as an example. The OSK_KEY_NAME is the name of the (public) key that will be "injected" on an image before it is booted. For instance, in OpenStack, the key is normally injected in ```/root/.ssh/authorized_keys```, allowing a user to login on a VM after the boot as root. This attribute refers to a key that is managed directly by the OpenStack cloud.

On other hand, OSK_SSH_KEY_NAME is the name of the key used to login on a VM as the user (non-root) specified by OSK_LOGIN. This key will not (necessarily) be injected on the image. It is expected that the key and username specified by OSK_SSH_KEY_NAME and OSK_LOGIN are pre-defined on the VM. These attributes are not managed (or known at all) by the OpenStack cloud.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#cq)

***
***

## Setup

**SQ1**: <a name="sq1"/>What do I need in order to start using CBTOOL?

SA1: Three things. 

a) Access to an IaaS (public or private) cloud (see the list of clouds supported [here] (https://github.com/maugustosilva/cbtool/wiki/DOC:-Supported-Clouds). 

b) One or more images that are prepared to be used with CBTOOL (see how to do it [here] (https://github.com/maugustosilva/cbtool/wiki/HOWTO:-Preparing-a-VM-to-be-used-with-CBTOOL-on-a-real-cloud)). 

c) A VM or HOST (with network access to the cloud), were CBTOOL can be installed (see how to do it [here] (https://github.com/maugustosilva/cbtool/wiki/HOWTO:-Initial-Installation)).

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#sq)

***

**SQ2**: <a name="sq2"/>What is my "private" cloud configuration file? Where is it located?

SA2: Your "private" configuration file contains configuration changes made on CBTOOL when running on your environment, as explained [here](https://github.com/maugustosilva/cbtool/wiki/DOC:-Configuration-Objects). By the default, CBTOOL looks for a file called ```(your username)_cloud_definitions.txt``` in ```~/cbtool/configs```, but you can indicate any other file by just running the tool's CLI with the ```--config``` option (e.g. ```~/cbtool/cb --config <another cloud configuration file>.txt```).

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#sq)

***

**SQ3**: <a name="sq3"/>I have an external Redis/MongoDB node (or set of nodes) that I would like to use as _Object Store_/_Metric Store_ for CBTOOL. Which configurations do I need to change to "point" CBTOOL to these?

SA3: **UPDATE: The "shared" attribute is now the default for _Object and Metric Stores_.**

Assuming that the _Object and Metric Stores_ are reachable through IP address "ABC", add the following line to your [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2): 

...
```
[OBJECTSTORE]
HOST = ABC
USAGE = shared
```
...
````
[METRICSTORE]
HOST = ABC
USAGE = shared
```
...

...
````
[LOGSTORE]
HOST = ABC
USAGE = shared
```
....

Please note the "shared" attribute means that CBTOOL will stop controlling the Stores' state (i.e., it will stop trying to automatically start it every time the CLI is run). Also keep in mind that it is important for the network latency between the CBTOOL orchestrator node, this external node that houses the _Object Store_/_Metric Store_ and the instantiated VMs might play an important role, specially when performance data is being collected at a high frequency.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#sq)

***

**SQ4**: <a name="sq4"/>Do you have any sizing guidelines for the CBTOOL orchestrator node?

SA4: The CBTOOL code is being constantly optimized, so expect these guidelines to change frequently. The sizing of the orchestrator node is closely related to the size of the experiment (in numbers of simultaneously active VMs) to be executed. In CBTOOL the primary source of resources consumption is the _Object Store_ and _Metric Store_. The resource amount consumed by this source is closely related to the number of running VMs, since each VM keeps updating/accessing both stores continuously. A second source of resource consumption are the _Virtual Application Submitters_. Since each VAppS is managed by a pair of python daemons running on the orchestrator node, the resource amount is directly related to the number of simultaneously running VAppS on a given experiment.

A good rule of thumb for processing power sizing is two cores for all CBTOOL daemons (list of daemons [here](https://github.com/maugustosilva/cbtool/wiki/DOC:-Detailed-Architecture)), plus 1 core for every 2000 VMs (again, simultaneously active VMs), plus 1 core for every 200 VAppS. For memory, the rule of thumb is 2 GB of RAM for all daemons, plus 5 MB for every VM, plus 100 MB for every VAppS.

An alternative deployment architecture, where an external Redis server is used as the _Object Store_ and an external MongoDB is used as the _Metric Store_, is recommended in order to make CBTOOL much more scalable (both Redis and MongoDB can be scaled-out). [Please check the details on how to configure CBTOOL to use external servers](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq3). Evidently, in this particular case, the CBTOOL orchestration node sizing requirements can be greatly reduced.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#sq)

***

**SQ5**: <a name="sq5"/> Can I run multiple instances of CBTOOL on the same orchestrator node?

SA5: Yes, **as long as each instance is ran under a different user** (this is extremely important). For each user, change the following parameters on your [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2), picking different values for each user:

```
[OBJECTSTORE]
DBID = 10

[LOGSTORE]
PORT = 5137

[FILESTORE]
PORT = 10037

[VPN]
SERVER_PORT = 11037

[API_DEFAULTS]
PORT = 7037

[GUI_DEFAULTS]
PORT = 8037
```

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#sq)

***

**SQ6**: <a name="sq6"/> I want to run the CBTOOL Orchestrator Node (ON) outside the cloud/I want to run a single large CBTOOL ON that benchmarks multiple clouds. How should I configure CBTOOL?

SA6: First of all, please keep in mind that for Public clouds (e.g., Amazon EC2, Digital Ocean), it is possible to instruct CBTOOL to configure the instances through the public network, while letting the actual load generating processes on the _Virtual Application_ (VApp) to be executed over the private network. For instance, adding the following parameters to your [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2) will allow you to run the ON locally

```
[VM_DEFAULTS : EC2_CLOUDCONFIG]
RUN_NETNAME = private
PROV_NETNAME = public
```

Please note that this configuration assumes that actual instances that form a VApp can send data back to the Orchestrator Node outside of the cloud. For private clouds, such as OpenStack and CloudStack, there is a whole gamut of options described on this [how to](https://github.com/maugustosilva/cbtool/wiki/HOWTO:-Run-the-CloudBench-orchestrator-outside-of-the-cloud-%28or-with-multiple-tenant-networks%29) will show you how to do this.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#sq)

***
***

## Use

***

**UQ1**: <a name="uq1"/>What is the difference between ```--soft_reset``` and ```--hard_reset``` ?

UA1: "Soft Reset" kill all running CBTOOL daemons (list of daemons [here](https://github.com/maugustosilva/cbtool/wiki/DOC:-Detailed-Architecture)) and cleans up the _Object Store_. "Hard Reset" goes beyond that by also removing any old log files from the _Log Store_, and removes all the collected performance data from the _Metric Store_. The cleanup of the _Metric Store_ is kind of a big deal. **If you didn't extract all values from the _Metric Store_ to comma-separated value files using the command ```monextract```, you will lose experiment data permanently.**

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#uq)

***

**UQ2**: <a name="uq2"/>I just want the instantiate VMs, but don't want them to run any application. I just want to see the cloud's provisioning performance with "zero application load". Can I do that with CBTOOL?

UA2: Yes. Just deploy one or more instances of the _Virtual Application_ (VApp) called _NullWorkload_. On the CLI, type ```aiattach nullworkload```

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#uq)

***

**UQ3**: <a name="uq3"/> How can I quickly check the number of VMs failed/deployed?

UA3: Just use the ```stats``` command, and look for the counters under the "------------------ EXPERIMENT-WIDE COUNTERS ------------------" section.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#uq)

***

**UQ4**: <a name="uq4"/> I have a VM image that was configured to run a certain application with a username different than the username that is indicated on the VM role template. Is there a way for me to specify a per-_Virtual Application_-type login for each VM "role"?

UA4: This can be accomplished in three ways:

1) Just re-define the VM role attributes directly on your private [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2), on the "VM_TEMPLATES" _Configuration (Global) Object_, just as described [here](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq3)
 
Example:
```
[VM_TEMPLATES : OSK_CLOUDCONFIG]
CASSANDRA = size:m1.medium, imageid1:cb_speccloud_cassandra_2111, login:cbuser
SEED = size:m1.medium, imageid1:cb_speccloud_cassandra_2111, login:cbuser
```

2) Just use the ```typealter``` command to specify a different login for each VM "role" on your _Virtual Application_. Also described in further detail [here](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq3) 

For instance, suppose that the VM with role "db2" has to be accessed using the user "db2user", while the other VM "roles" ("client_daytrader", "was") on the _Virtual Application_ "ibm_daytrader" can be accessed by the user "causer". By issuing the command ```typealter ibm_daytrader db2_login db2user```, CBTOOL will make sure that db2 VMs will always be contacted using this particular user.  

3) Finally, the specific parameters can be [dynamically overridden](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq4) during a _VApp_ deployment. For instance, the command ```aiattach ibm_daytrader default default none none none db2_login=db2user,was_login=appuser``` will override whatever is defined on the [here](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq3) or what was defined through the ```typealter``` command.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#uq)

***

**UQ5**: <a name="uq5"/> Can I extract collected performance data directly from the _Metric Store_?

UA5: Yes. Take a look at this [how to](https://github.com/maugustosilva/cbtool/wiki/HOWTO:-Extract-performance-data-directly-from-the-Metric-Store)

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#uq)

***

**UQ6**: <a name="uq6"/> How can I experiment with VM image capture on a cloud?

UA6: Assuming that your cloud supports the "capture" operation from within CBTOOL - the support is clearly specified in the [supported clouds list] (https://github.com/maugustosilva/cbtool/wiki/DOC:-Supported-Clouds) - individual _Virtual Machines_ (i.e. VMs that do not belong to any _VApp_) can be captured with the command ```vmcapture VM_NAME```, while _Virtual Applications_ can be captured with the command ```aicapture AI_NAME```. Please note that in the case of the _Virtual Applications_, CBTOOL will capture only one of the VMs that are part of the _VApp_, just destroying all others in the process.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#uq)

***

**UQ7**: <a name="uq7"/> I know that CBTOOL keeps polling the cloud in order to determine when VMs become "active" (i.e., the instance started the booting process). How can I control the polling frequency?

UA7: Both the number of polling attempts (for each VM creation) and the interval between attempts are controlled by the ```UPDATE_FREQUENCY``` and ```UPDATE_ATTEMPTS``` attributes on the [configuration object](https://github.com/maugustosilva/cbtool/wiki/DOC:-Configuration-Objects) _VM_DEFAULTS_. If you want to change these, just add the following entry to your [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2): 

```
[VM_DEFAULTS]
UPDATE_FREQUENCY = SECONDS BETWEEN STATUS REQUESTS FROM THE CLOUD
UPDATE_ATTEMPTS = NUMBER OF TIMES STATUS REQUESTS ARE MADE BEFORE DECLARING THAT VM FAILED TO START
```

Please note that a similar attribute pair exists for other configuration objects, such as _AI_DEFAULTS_ (e.g., how many time should an application start script attempted to be executed before declaring a _Virtual Application_ deployment as failed) and _AIDRS_DEFAULTS_ (e.g., what is the interval between checks if a given _Virtual Application_ already past its lifetime). The **default** value for all parameter pairs on each configuration object is taken for _MAIN_UPDATE_FREQUENCY_ and _MAIN_UPDATE_ATTEMPTS_, specified in the USER-DEFINED section of your [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2).

**IMPORTANT** : keep in mind that this parameter can be changed in any of the 3 ways discussed [here](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq3) and [here](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq4) (i.e., by changing the [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2), by issuing the CLI/API ```cldalter vm_defaults <parameter> <value>``` or by dynamically overriding the parameters during an ```vmattach``` or ```aiattach``` CLI/API call).

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#uq)

***

**UQ8**: <a name="uq8"/> How can I control the operation (e.g., vmattach) parallelism in CBTOOL?

UA8: In CBTOOL specific operations, executed over specific objects, can be configured with different degrees of parallelism. For instance, to set the parallelism for operations against _Virtual Application_ instances, the following parameters can be set in your [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2) (here the default values for a generic cloud are shown)
...
```
[AI_DEFAULTS]
ATTACH_PARALLELISM = 1
DETACH_PARALLELISM = 20
EXECUTE_PARALLELISM = 6
RUNSTATE_PARALLELISM = 5
```
...

IMPORTANT: These same parameters are used by CBTOOL during the execution of the "clddetach" operation.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#uq)

***

**UQ9**: <a name="uq9"/> How can I debug vmattach errors in the post-instance start phase?

UA9: [Debug instructions](https://github.com/maugustosilva/cbtool/wiki/HOWTO:-Debug-initial-setup)

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#uq)

***
***

## Development

***

**DQ1**: <a name="dq1"/> I want to add a new Cloud Adapter for CBTOOL, and I verified that this new Cloud Model is fully supported by LibCloud (https://libcloud.apache.org/). How should I proceed?

DA1: CBTOOL’s layered architecture was intended to allow the framework to be incrementally expanded in a non-intrusive (i.e., minimal to no changes to the existing “core” code) and incremental manner. ** As of now (early 2017), it is highly recommended that any new Cloud Adapter developed for CBTOOL should follow the guidelines laid out here. **

While multiple Cloud Adapters are already available, new adapters are constantly added. In order to facilitate this work, a new generic "LibCloud" meta-adapter (````~/cbtool/lib/clouds/libcloud_common.py```) was made available, which allows a new Cloud-specific adapter to be developed by writing as little as 50 lines of code. This new meta-adapter using the libcloud-based method includes support for the following CBTOOL operations/features: 

a. create/destroy instances

b. image capture (from a running instance) and deletion. 

c. multi-tenancy (using multiple accounts at the same time) 

d. create (and attach)/destroy block storage volumes 

e. multi-region support 

f. cloud-init support for both SSH-keys and OpenVPN.

The things that our simplified libcloud-support does **NOT**  include: 

I. floating IP addresses 

II. block storage snapshot management 

III. other esoteric functions provided by individual libcloud-based cloud providers.

For example, if you have some “special” feature supported by your cloud which is not standard, such as, docker-specific commands, or auto-configuration of a secret feature that only your cloud knows about, then the simplified libcloud-approach is not for you. You will want to go with the [native approach](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2). Assuming that an adapter for a “New Awesome Cloud” (nac) will be written, here we have the required steps summarized:

1. Using ```~/cbtool/configs/templates/_digitalocean.txt``` as an example, create ```~/cbtool/configs/templates/_nac.txt```:
A simple ```cp ~/cbtool/configs/templates/_digitalocean.txt ~/cbtool/configs/templates/_nac.txt``` should be enough.

2. Using ```~/cbtool/lib/clouds/do_cloud_ops.py``` as an example, create ```~/cbtool/lib/clouds/nac_cloud_ops.py```.
Again, a simple ```cp ~/cbtool/lib/clouds/do_cloud_ops.py ~/osgcloud/cbtool/lib/clouds/nac_cloud_ops.py``` should be sufficient.

3. Read the documentation in the ```__init__``` function at the beginning of the file ```~/cbtool/lib/clouds/libcloud_common.py```. Edit your own file ```~/cbtool/lib/clouds/nac_cloud_ops.py``` and adapt the options to the ```__init__``` function to match the features supported by your libcloud-based cloud. For example, if you don’t need SSH keys via cloud-init, or you don’t support cloud-init at all, then set those respective options to False. Most options are optional. While the DigitalOcean adapter makes more complete use of all the libcloud features, your cloud may not need them all.

3. In the pre_create_vm function, this is where you would add any additional overrides to the function which actually launches VMs to your cloud. Many clouds provide special python keyword arguments to the libcloud create_node() function which are special to your individual cloud. If this is true, then add the respective keyword arguments to the pre_create_vm function. See the example used in the DigitalOcean adapter for such an override: ```~/cbtool/lib/clouds/do_cloud_ops.py```.

4. Once you are done, you should have a very short cloud adapter. The recommended way to test the new adapter is to start with a simple “cldattach npc TESTNPCCLOUD”, followed by “vmcattach all”, directly on CBTOOL’s CLI.

   This operation will ensure that vmccleanup and vmcregister methods are properly implemented.

5. At this point, select an image that contains a "vanilla" Ubuntu/Centos/RHEL/Fedora image. You can test the instance creation with ```vmattach check:<SELECTED IMAGEID>```, and instance destruction with ```vmdetach youngest```.

If you are running into trouble adding the new adapter, we will be more than happy to help you on the mailing lists. Join the lists and let us know how it goes.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#cq)

***

**DQ2**: <a name="dq2"/> I want to add a new Cloud Adapter for CBTOOL, and I **cannot** use LibCloud (https://libcloud.apache.org/). How should I proceed?]

DA2: CBTOOL’s layered architecture was intended to allow the framework to be incrementally expanded in a non-intrusive (i.e., minimal to no changes to the existing “core” code) and incremental manner. **First of all, make sure that you cloud is indeed not covered on the extensive list provided by [LibCloud]( https://libcloud.readthedocs.io/en/latest/supported_providers.html)**.

While multiple Cloud Adapters are already available, new adapters are constantly added. These adapters can be divided in two broad classes, following the Cloud’s classification, white-box and black-box (i.e., public). It is recommended that, for the addition of a new cloud adapter, one uses either OpenStack (in case of white box) or EC2 (in case of black-box) as examples.

Assuming that an adapter for a “New Public Cloud” (npc) will be written, here is
the summarization of the required steps.

1. Using ```~/cbtool/configs/templates/_ec2.txt``` as an example, create ```~/cbtool/configs/templates/_npc.txt```:

2. A simple ```cp ~/cbtool/configs/templates/_ec2.txt ~/cbtool/configs/templates/_npc.txt``` should be enough
Using ```~/cbtool/lib/clouds/ec2_cloud_ops.py``` as an example, create ```~/cbtool/lib/clouds/npc_cloud_ops.py```.
Again, a simple ```cp ~/cbtool/lib/clouds/ec2_cloud_ops.py ~/cbtool/lib/clouds/npc_cloud_ops.py``` should be enough.
Open the file ```~/cbtool/lib/clouds/npc_cloud_ops.py``` and start by changing lines 37-38 (import New Public Cloud’s native python client) and line 40 (rename Ec2Cmds into NpcCmds)

3. CBTOOL’s abstract operations are mapped to five mandatory methods in the (newly created by the implementer) class NpcCmds:

   * vmccleanup
   * vmcregister
   * vmcunregister
   * vmcreate
   * vmdestory
   * vmcapture

4. In addition to the mandatory mapping methods, the following methods are also part of each Cloud adapter:

   * get_description
   * connect
   * check_networks
   * check_images
   * check_ssh
   * check_security_group
   * discover_hosts
   * test_vmc_connection
   * is_vm_running
   * is_vm_ready
   * get_ip_address
   * get_instances
   * get_images
   * get_networks
   * vm_placement

7. In addition to the “mandatory” methods one might opt for (as shown in the aforementioned table of already existing Cloud Adapters) to implement “optional” operations, such as “vmcapture” and “vmrunstate” (both additional methods in the same class).

   * vmcapture
   * vmrunstate
   * vmmigrate
   * vmresize
   * imgdelete

    It is also possible to add the ability for persistent storage attachment and
detachment (i.e., “virtual volumes”) through the methods “vvcreate” and “vvdestroy”.

   * vvcreate
   * vvdestroy

9. Finally, it is important to remember that the parameters in _npc.txt will have to be changed taking into account specific features on this cloud.

10. The recommended way to test the new adapter is to start with a simple “cldattach npc TESTNPCCLOUD”, followed by “vmcattach all”, directly on CBTOOL’s CLI.

   This operation will ensure that vmccleanup and vmcregister methods are properly implemented.

11. At this point, select an image that contains a "vanilla" Ubuntu/Centos/RHEL/Fedora image. You can test the instance creation with ```vmattach check:<SELECTED IMAGEID>```, and instance destruction with ```vmdetach youngest```.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#cq)

***

**DQ3**: <a name="dq3"/>I am creating a new _Virtual Application_ (VApp) type for CBTOOL. How can I debug my  application-specific "setup" configuration scripts?

DA3: [Debug instructions](https://github.com/maugustosilva/cbtool/wiki/HOWTO:-Debug-initial-setup)

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#dq)

***
***

## Workloads

**WQ1**: <a name="wq1"/>I see that CBTOOL can run a variety of different benchmarks/workloads. Will CBTOOL install these applications (e.g., Hadoop, MySQL, DB2, WebSphere) on the VMs automatically for me?

WA1: No. CBTOOL assumes that the application binaries are already installed on the image. It will configure and start the applications automatically (as explained [here] (https://github.com/maugustosilva/cbtool/wiki/DOC:-Virtual-Application-Deployment)) but you will have to perform the initial install. Some (but not all) workloads do have an automated installer, which can be invoked with ```~/cbtool/install --wks <workload type>```. Not however, that you still have to: a) boot a VM, b) run the installer, c) run ```~/cbtool/scripts/common/cb_prepare_for_capture.sh```, d) capture the VM and e) add the VM back into the ```[VM_TEMPLATES]``` section of your [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2).

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#wq)

***

**WQ2**: <a name="wq2"/>I know that the _Virtual Application Submitters_ can continuously deploy _Virtual Applications_ with a certain arrival rate. What I want is to deploy a bunch of _Virtual Applications_ **at once** (i.e., "bulk arrival"). Can I do that with CBTOOL?

WQ2: Yes. On the CLI, just type ```aiattach <vapp type> async=N``` (where N is the number of _Virtual Applications_)

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#wq)

***

**WQ3**: <a name="wq3"/>Can I use CBTOOL to just deploy a _Virtual Application_, without generating load after it is started?

WQ3: Yes. On the CLI, just type ```cldalter ai_defaults dont_start_load_manager=true```. After this, any VApp deployed with ```aiattach (vapp type)``` will just be deployed, without generating any application load.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#wq)

***

**WQ4**: <a name="wq4"/> I have a _Virtual Application Submitter_ (VAppS) (_Application Instance Deployment Request Submitter_ (AIDRS)) and just want to have it immediately stopping the deployment of new _Virtual Application_ instances, while still removing the ones already created, once their lifetime expires. How can I do it? 

WA4: Instead of removing the _Virtual Application Submitter_, which would result on _Virtual Application_ instances created by this particular VAppS dangling perpetually (since no process is left to make sure that each individual VApp by deployed by this _Virtual Application Submitter_ is removed when their lifetime expires), the VAppS can be put on the "stopped" state. On CBTOOL's CLI, type the command ```statealter VAppS_NAME stopped```. To resume normal operation on the _Virtual Application Submitter_, use the command ```statealter VAppS_NAME attached```.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#wq)

***

**WQ5**: <a name="wq5"/> Can I set SLA targets for _Virtual Application_ provisioning time and performance?

WA5: Yes, CBTOOL now has rudimentary support for SLA tracking. Great care was taken to make sure that this new capability is non-intrusive to users that prefer to have their SLA tracking done from the outside. Two kinds of SLA tracking are possible, provisioning and runtime.

If a VM is deployed with the attribute "sla_provisioning_target" set, then CBTOOL will calculate, at the end of the provisioning, if the total time taken to provision is smaller than the specified value, adding a new attribute - "sla_provisioning" - with values "ok" or "violated" to the VM. In addition to it, it will also add the VM to a "view" (i.e., a list of objects that share a common attribute) that can be queried at any time.

Example for SLA provisioning:

* CLI: ```aiattach open_daytrader default default none none none mysql_sla_provisioning_target=50,geronimo_sla_provisioning_target=50,client_daytrader_sla_provisioning=50``` (where the parameters ```default default none none none``` are kept as defaults).
* API: ```apiconn.appattach(<CLOUDNAME>, "open_daytrader", temp_attr_list = "mysql_sla_provisioning_target=50,geronimo_sla_provisioning_target=50,client_daytrader_sla_provisioning=50")```

These commands will instruct CBTOOL to automatically check if the total provisioning time for each VM role on this _Virtual Application_ type does not exceed 50 seconds, and then place each VM on a list of VMs with violated or fulfilled SLA provisioning. 

These _VM_ lists automatically compiled (also known as "views" internally by CBTOOL) can be accessed by the command ```viewshow```.

A list of VMs who violated the provisioning SLA can be obtained with ```viewshow vm sla_provisioning violated```, while a list of VMs who fulfilled the SLA can be with obtained with ```viewshow vm sla_provisioning ok```. The API equivalent of these commands is *api.viewshow("TESTSIMCLOUD", "VM", "SLA_PROVISIONING", "OK")*.

Example for SLA runtime:

* CLI: ```aiattach iperf default default none none none sla_runtime_target_bandwidth=1000-gt``` (where the parameters ```default default none none none``` are kept as defaults).
* API: ```apiconn.appattach(<CLOUDNAME>, "iperf", temp_attr_list = "sla_runtime_target_bandwidth=1000-gt")```

This will instruct CBTOOL to automatically check if the reported application bandwidth is smaller than 1000 (that is controlled by "gt" or "greater than" and "lt"  or "less than"), and then place the VM on a list of VMs with violated or fulfilled the SLA runtime. 

A list of VMs who violated the SLA can be obtained with ```viewshow vm sla_runtime violated```, while a list of VMs who fulfilled the SLA can be with ```viewshow vm sla_runtime ok```. The API equivalent of these commands is *api.viewshow("TESTSIMCLOUD", "VM", "SLA_RUNTIME", "OK")*.

**IMPORTANT** : Please note that method of setting SLA parameters dynamically is an alternative that avoids the need for changes directly your [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2). It is the recommended method for the setting of SLA, and is presented in a more complete form [here](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq4).

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#wq)

***

**WQ6**: <a name="wq6"/> Can I "scale-out" (i.e., increase the number of VMs) an already deployed _Virtual Application_ instance?

WA6: Yes, CBTOOL has the CLI command (and API call) "airesize" to this end. For instance, the command ```airesize TESTCLOUD ai_1 hadoopslave +1``` would add one additional Hadoop slave node (VM) to the already running _VApp_ ai_1. Conversely, a Hadoop slave node (VM) could be removed with ```airesize TESTCLOUD ai_1 hadoopslave -1```.
Please note that, while the airesize command could be applied to any _Virtual Application_ type, it is basically intended to be used with "scale-out" workloads (_Vapp_ types), such as Hadoop and HPCC.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#wq)

***

**WQ7**: <a name="wq7"/> Can I attach data volumes to individual VM instances while deploying _Virtual Applications_?

WA7: Yes, provided that your Cloud (and Cloud Adapter) supports additional data volumes. Using the the _Virtual Application_ type "cassandra_ycsb" as an example, add the following section on your [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2):

```
[AI_TEMPLATES : CASSANDRA_YCSB]
YCSB_CLOUD_VV = 10
SEED_CLOUD_VV = 10
```

This will instruct CB to create (and attach) a 10 GB Virtual Volume for each VM with the role the role "seed" or "ycsb" while deploying a new "cassandra_ycsb" _VApp_.


**IMPORTANT** : keep in mind that this parameter can be changed in any of the 3 ways discussed [here](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq3) and [here](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq4) (i.e., by changing the [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2), by issuing the CLI/API ```typealter <vapp type> <parameter> <value>``` or by dynamically overriding the parameters during an ```aiattach``` CLI/API call).
 
[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#cq)

***

**WQ8**: <a name="wq8"/> Can I deploy a VM to act as load balancer between two application tiers in a given _Virtual Application_ instance?

WA8: Yes, but only for _Virtual Application_ types where the inclusion of a "Load Balancer" instance is applicable. First, check if the parameter ```load_balancer_supported``` is ```True``` for the considered _VApp_ type, through the use of the command ```typeshow```. 
For instance ```typeshow open_daytrader``` will show that this _VApp_ type does support a load balancer instance. In this is the case, just add a section to you [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2):

```
[AI_TEMPLATES : OPEN_DAYTRADER]
LOAD_BALANCER = $True
```

**IMPORTANT** : keep in mind that this parameter can be changed in any of the 3 ways discussed [here](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq3) and [here](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq4) (i.e., by changing the [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2), by issuing the CLI/API ```typealter <vapp type> <parameter> <value>``` or by dynamically overriding the parameters during an ```aiattach``` CLI/API call).

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#wq)

***
***

## Cloud-Specific

***

### OpenStack

***

**CSOSKQ1**: <a name="csoskq1"/>Can CBTOOL's OpenStack cloud adapter be used to instantiate VMs on RackSpace?

CSOSKA1: Yes. While installing the dependencies on the CBTOOL orchestrator node (see how to do it [here] (https://github.com/maugustosilva/cbtool/wiki/HOWTO:-Initial-Installation), install the python novaclient with the Rackspace authentication extensions with ```sudo pip install rackspace-novaclient``` (if you already installed the "regular" python-novaclient, just use ```sudo pip install --upgrade rackspace-novaclient```).

The OpenStack (OSK) section of your configuration file should look like this:
```
[USER-DEFINED : CLOUDOPTION_TESTOPENSTACK ]
OSK_ACCESS = https://identity.api.rackspacecloud.com/v2.0/
OSK_CREDENTIALS = ```YOUR_RACKSPACE_USER```-```YOUR_RACKSPACE_API_KEY```-```YOUR_RACKSPACE_USER```
OSK_SECURITY_GROUPS = default
OSK_INITIAL_VMCS = DFW:sut
OSK_LOGIN = cbuser
```

The possible values for the OSK_INITIAL_VMCS attribute are either "DFW:sut", "ORD:sut", or both.
The "RACKSPACE_API_KEY" can be obtained from the "Rackspace Control Panel". Go to the upper right corner, and click on the drop-down menu where your user name is.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#csoskq)

***

**CSOSKQ2**: <a name="csoskq2"/> Can I use CBTOOL with OpenStack's Nova "Fake Driver"?**

CSOSKQ2: Yes. When using the OpenStack Nova Fake Driver, CBTOOL needs to be instructed to forfeit the execution of any steps beyond the number 5 (as shown in the [Deployment Detailed Timeline](https://github.com/maugustosilva/cbtool/wiki/DOC:-Detailed-Virtual-Application-Deployment-Steps)). After all, there will be no actual VM to connect to, and thus the checking of the boot ending, the upload of a copy of the code, and the generic and application startup processes cannot be performed. To this end, execute the following commands:

```cldalter vm_defaults check_boot_complete wait_for_0```

```cldalter vm_defaults transfer_files False```

```cldalter vm_defaults run_generic_scripts False```

```cldalter ai_defaults run_application_scripts False```

```cldalter ai_defaults dont_start_load_manager true```

With these commands in place, CBTOOL will basically issue a provisioning request to nova-api, wait until the instance state is "ACTIVE", and the consider the provisioning done.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#csoskq)

***

**CSOSKQ3**: <a name="csoskq3"/> When using CBTOOL with the OpenStack Cloud Adapter, can I instruct it to create each new VM or _Virtual Application_ on its own tenant/network/subnet/router?

CSOSKA3: CBTOOL has the ability to execute generic scripts at specific points during the VM attachment (e.g., before the provision request is issued to the cloud, after the VM is reported as "started" by the cloud). A [small example script](https://github.com/maugustosilva/cbtool/blob/master/scenarios/scripts/osk_multitenant.sh) which creates a new keystone tenant, a new pubkey pair, a new security group and a neutron network, subnet and router was made available to under the "scenarios/util" directory. 

To use it with VMs (i.e., each VM on its own tenant/network/subnet/router) issue the command ```cldalter vm_defaults execute_script_name=/home/cbuser/cbtool/scenarios/scripts/osk_multitenant.sh``` on the CLI. After this each new VM that is attached with a command like ```vmattach tinyvm auto empty default execute_provision_originated``` will execute the aforementioned script. In case of the API, just add the parameter "pause_step" to the call (e.g., ```api.vmattach(<CLOUDNAME>, "hadoopslave", pause_step = "execute_provision_originated")```).

To use it with _Virtual Applications_ (i.e., ALL VMs belonging to a VApp on its own tenant/network/subnet/router) issue the command ```cldalter ai_defaults execute_script_name=/home/cbuser/cloudbench/scenarios/scripts/osk_multitenant.sh``` on the CLI. After this each new VAPP that is attached with a command like ```aiattach nullworkload default default none none execute_provision_originated``` will execute the aforementioned script. In case of the API, just add the parameter "pause_step" to the call (e.g., ```api.appattach(<CLOUDNAME>, "iperf", pause_step = "execute_provision_originated")```).

Please note that the commands listed on the script will be executed *from the Orchestrator node*, and thus require the existence of all relevant OpenStack CLI clients (e.g., openstack, nova and neutron) present there.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#csoskq)

***

**CSOSKQ4**: <a name="csoskq4"/> Can I instruct CBTOOL to create instances which will "boot from (Cinder) volume"?

CSOSKA4: Yes. Just add the following section on your [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2):

```
[VM_DEFAULTS]
CLOUD_VV = 10 GB
BOOT_FROM_VOLUME = $True

```

Similarly to what was discussed [here](), it is possible to have only specific _VM_ roles within an _Virtual Application_ to boot from a Virtual Volume:

```
[AI_TEMPLATES : CASSANDRA_YCSB]
YCSB_CLOUD_VV = 10
YCSB_BOOT_FROM_VOLUME = $False
SEED_CLOUD_VV = 10
SEED_BOOT_FROM_VOLUME = $True
```

**IMPORTANT** : keep in mind that this parameter can be changed in any of the 3 ways discussed [here](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq3) and [here](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq4) (i.e., by changing the [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2), by issuing the CLI/API ```typealter <vapp type> <parameter> <value>``` or by dynamically overriding the parameters during an ```aiattach``` CLI/API call).

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#csoskq)

***

**CSOSKQ5**: <a name="csoskq5"/> I am running CBTOOL against an OpenStack cloud that does not have Cinder and/or Neutron Endpoint. How can I tell CBTOOL to not try to contact these Endpoint URLs?

CSOSKA5: Just add the following section on your [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2):

```
[VM_DEFAULTS : OSK_CLOUDCONFIG]
USE_CINDERCLIENT = $False
USE_NEUTRONCLIENT = $False
```

***

**CSOSKQ6**: <a name="csoskq6"/> Do you support Keystone V3?

CSOSKA6: Not at the moment. Working on it.

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#csoskq)

***

### Docker/Swarm (Parallel Docker Manager - PDM)

**CSPDMQ1**: <a name="cspdmq1"/> My Docker/Swarm cluster is configured in such a way that each newly created Docker instance gets an IP address that is directly reachable by nodes outside the cluster. I have no need to make the instance reachable through a port (by default, port 22 on the instance) exposed on the host. How can I tell CBTOOL to stop exposing the ports?

CSPDMA1: By default, CBTOOL maps the port 22 on each instance to a port on the host, using the value of the parameter ```PORTS_BASE``` on ```[VM_DEFAULTS : PDM_CLOUDCONFIG]``` (by default 10,000), to calculate the port number: ```VM_NUMBER + PORTS_BASE```. In case your CBTOOL Orchestrator node can directly access access each instance through an IP address that it is valid/reachable even outside the Docker/Swarm cluster (in addition to several CNI plugins, even a simple tool such as [pipework](https://github.com/jpetazzo/pipework) can accomplish it), you just need to add the following section to your [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2):

```
[VM_DEFAULTS : PDM_CLOUDCONFIG]
PORTS_BASE = $False
```

**IMPORTANT** : keep in mind that this parameter can be changed in any of the 3 ways discussed [here](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq3) and [here](https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-cq4) (i.e., by changing the [private configuration file] (https://github.com/maugustosilva/cbtool/wiki/FAQ#wiki-sq2), by issuing the CLI/API ```cldalter <vapp type> <parameter> <value>``` or by dynamically overriding the parameters during an ```aiattach``` or ```vmattach```CLI/API call).

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#csoskq)

***

**CSPDMQ2**: <a name="cspdmq2"/> How can I expose additional ports from the instance through the host?

CSPDMA2: 

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#csoskq)

***

**CSPDMQ3**: <a name="cspdmq3"/> How can I expose additional, custom devices from the host to each Docker instance (such as GPUs)?

CSPDMA3: 

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#csoskq)

***

**CSPDMQ4**: <a name="cspdmq4"/> I see that, by default, images are being pulled directly from the ```ibmcb``` account on Docker Hub, and they are all Ubuntu-based. How can I change this

CSPDMA4: 

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#csoskq)

***

### NoOp

***

**CSNOPQ1**: <a name="csnopq1"/> Can I use CBTOOL to deploy and run _Virtual Applications_ on bare-metal nodes, or even pre-deployed, already running VMs?

CSNOPA1: Yes, in a limited fashion. Please take a look at the [NO Operation cloud adapter](https://github.com/maugustosilva/cbtool/wiki/HOWTO:-Use-the-NOOP-cloud-adapter).

[Top](https://github.com/maugustosilva/cbtool/wiki/FAQ#csnopq)

***