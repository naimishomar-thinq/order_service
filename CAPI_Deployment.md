Noren CAPI Deployment
v2.21.0
Jul 07, 2026
Kambala Solutions Private Limited

Noren CAPI Deployment v2.21.0
Proprietary Notice
This document is the property of Kambala Solutions Private Ltd. In exchange for receiving this document,
the recipient agrees to keep all information contained in it confidential and not to duplicate or otherwise
make it available to anyone outside the group who will be evaluating its contents, with the exception of
any information that was already known to the recipient before it was provided by Kambala Solutions
Private Ltd. or that becomes publicly known.
Reproduction, distribution, or transmission in any form without prior written consent of Kambala
Solutions Private Limited is prohibited. Unauthorized use may lead to legal action.
Henceforth, Kambala Solutions Private Ltd. will also be referred as KSPL for all extent
and usage in this document.
Document Name Noren CAPI Deployment
Document Code KSPL_Noren CAPI Deployment_001
Document Information Steps to deploy and configure Noren CAPI
Version v2.21.0
Owner KSPL IT
Classification Confidential [External]
Confidential [External] - Kambala Solutions Private Limited 2 of 16

Noren CAPI Deployment v2.21.0
Document Version History
Version Date Author Changes Approved By
v2.19.1 Feb 20, 2026 Jyothi - TriggerTime added in ThresholdAlertParams
structure.
- New API request GetDprThresholdDetails
added.
- New field lValidityTime added in all GTT
related APIs.
- Added Pause Field in GetEquitySipOrder and
GetEquitySipOrderAcct APIs.
- New API request GetEquitySipExpiredOrder
added.
- GetOrderMargin2 memory issue fix.
GetAllDprThresholdAlerts,GetISINDprThreshol
dAlerts added.
- string comparision optimization.
- Disabled Order Throttle validation for CAPI
Library integration .
v2.17.0 Nov 25, 2025 Jyothi New library for logs.
Confidential [External] - Kambala Solutions Private Limited 3 of 16

Noren CAPI Deployment v2.21.0
Table of Contents
1 Steps involved to install CAPI Library after version 2.15.0............................5
1.1 Check the System Configuration.....................................................................5
1.2 Setup Folder Structure.....................................................................................5
1.3 Get Domain Information for LIC_CODE.............................................................5
1.4 License Validation and Upgrade Guidelines......................................................6
1.5 Copy the Noren Libraries.................................................................................7
1.6 Copy the Noren CAPI Lib package...................................................................7
1.7 CAPI Package Structure...................................................................................8
1.8 Set up for RHEL9 environment inside the Docker container..............................9
1.9 Steps for Deployment with screenshot.............................................................9
2 Strategic Instance Segmentation for API High-Performance .....................12
2.1 The Multi-Tier Architecture............................................................................12
2.2 Key Technical Advantages.............................................................................12
3 Config-file Content..........................................................................................14
4 Home License Server Connectivity/Product Verification using Telnet......16
Confidential [External] - Kambala Solutions Private Limited 4 of 16

Noren CAPI Deployment v2.21.0
1 Steps involved to install CAPI Library after version 2.15.0
● Check the System Configuration
● Setup Folder Structure
● Get Domain Information for LIC_CODE
● Copy the Noren Libraries
● Copy the Noren CAPI Lib package
● CAPI Package Structure
● Set up for RHEL9 environment inside the Docker container.
● Steps for Deployment with screenshot
1.1 Check the System Configuration
It is a systems engineering process for establishing and maintaining consistency of a
product's performance, functional, and physical attributes with its requirements, design,
and operational information throughout.
Red Hat Enterprise Linux 9.3 (Plow)
g++ version 13.1.0 [C++ Compiler]
ldd version 2.34 [GNU Library]
ld version 2.35.2-42.el9 [GNU Linker]
as version 2.35.2-42.el9 [GNU Assembler]
1.2 Setup Folder Structure
[kambala@ ~]$ pwd
/home/kambala
[kambala@ ~]$ mkdir APPS LIBS LOGS LIC
1.3 Get Domain Information for LIC_CODE
Confidential [External] - Kambala Solutions Private Limited 5 of 16

Noren CAPI Deployment v2.21.0
[kambala@ ~]$ cd APPS
[kambala@ APPS ~]$ tar -zxvf get_domain_info.tar.gz
[kambala@ APPS ~]$ ./get_domain_info
get_domain_info : v7.11.0
HostName : Dell-Inspiron-15-3567
IPAddress : 192.168.78.17
MACAddress : AA:BB:CC:DD:EE:FF
[kambala@ ~]$ cd -
Highlighted details need to be shared with us, we shall provide the LIC Code.
If you are using CAPI.key, ensure that the key file is placed correctly and the
environment variable COZY_LICENSE_FILE_PATH points to its location.
[kambala@ ~]$ cd LIC
[kambala@ ~]$ ll
drwxr-xr-x 10 Dell Dell 12K Mar 23 14:19 ./
drwxr-xr-x 10 Dell Dell 12K Mar 23 14:19 ../
-rw-rw-r-- 1 Dell Dell 32 Mar 23 14:19 CAPI.key
[kambala@ ~]$ cd -
1.4 License Validation and Upgrade Guidelines
● If you are using a CAPI Key (e.g., KBR/Brokers):
License validation will not be impacted until your standard half-yearly expiration
date.
● If you are using a Machine-Based License Code:
i. Major/Minor Version Upgrades (e.g., v2.20.0 to v2.21.0): A new machine-
based license code is required. The existing license code will not be valid
after the upgrade.
ii. Patch Version Upgrades (e.g., v2.20.0 to v2.20.X like v2.20.1 or
v2.20.25): The existing machine-based license code continues to remain
valid. No new license code is required.
iii. If there are any changes to the hostname, IP address, or MAC address of a
server, the corresponding license code will become invalid and will need to
be regenerated.
Note: If you are planning a major or minor version upgrade (for example, upgrading to
v2.21.0), please request a new machine-based license code in advance to ensure
Confidential [External] - Kambala Solutions Private Limited 6 of 16

Noren CAPI Deployment v2.21.0
uninterrupted access.
1.5 Copy the Noren Libraries
[kambala@ ~]$ cd LIBS
[kambala@ LIBS ~]$ tar -zxvf CAPI_LIBS_RHEL9_20250801.tar.gz
[kambala@ LIBS ~]$ ll
lrwxrwxrwx. 1 Dell Dell 20 Aug 1 15:42 libcryptopp.so -> libcryptopp.so.8.2.0*
lrwxrwxrwx. 1 Dell Dell 20 Aug 1 15:42 libcryptopp.so.8 -> libcryptopp.so.8.2.0*
-rwxr-xr-x. 1 Dell Dell 44343976 Aug 1 15:40 libcryptopp.so.8.2.0*
lrwxrwxrwx. 1 Dell Dell 16 Aug 1 15:41 libcrypto.so -> libcrypto.so.1.1*
lrwxrwxrwx. 1 Dell Dell 16 Aug 1 15:41 libcrypto.so.1 -> libcrypto.so.1.1*
-rwxr-xr-x. 1 Dell Dell 3365280 Aug 1 15:40 libcrypto.so.1.1*
lrwxrwxrwx. 1 Dell Dell 24 Aug 1 15:41 libprotobuf.so -> libprotobuf.so.3.21.12.0*
lrwxrwxrwx. 1 Dell Dell 24 Aug 1 15:41 libprotobuf.so.32 -> libprotobuf.so.3.21.12.0*
-rwxr-xr-x. 1 Dell Dell 3743216 Aug 1 15:40 libprotobuf.so.3.21.12.0*
lrwxrwxrwx. 1 Dell Dell 17 Aug 1 15:42 libcares.so -> libcares.so.2.6.0*
lrwxrwxrwx. 1 Dell Dell 17 Aug 1 15:42 libcares.so.2 -> libcares.so.2.6.0*
-rwxr-xr-x. 1 Dell Dell 88632 Aug 1 15:40 libcares.so.2.6.0*
lrwxrwxrwx. 1 Dell Dell 16 Aug 1 15:41 libcurl.so -> libcurl.so.4.5.0*
lrwxrwxrwx. 1 Dell Dell 16 Aug 1 15:41 libcurl.so.4 -> libcurl.so.4.5.0*
-rwxr-xr-x. 1 Dell Dell 488448 Aug 1 15:40 libcurl.so.4.5.0*
lrwxrwxrwx. 1 Dell Dell 13 Aug 1 15:41 libssl.so -> libssl.so.1.1*
lrwxrwxrwx. 1 Dell Dell 13 Aug 1 15:41 libssl.so.1 -> libssl.so.1.1*
-rwxr-xr-x. 1 Dell Dell 689392 Aug 1 15:40 libssl.so.1.1*
-rw-rw-r-- 1 Dell Dell 26166451 Mar 21 17:07 CAPI_LIBS_RHEL9_20250801.tar.gz
1.6 Copy the Noren CAPI Lib package
[kambala@ ~]$ cd APPS
[kambala@ APPS ~]$ mkdir NOREN_LIB_API && cd NOREN_LIB_API
[kambala@ NOREN_LIB_API ~]$ tar -zxvf NOREN_LIB_API_v2.15.0.tar.gz
[kambala@ NOREN_LIB_API ~]$ v2.15.0
[kambala@ NOREN_LIB_API ~]$ ln -sf v2.15.0 current
[kambala@ NOREN_LIB_API ~]$ cd current
Confidential [External] - Kambala Solutions Private Limited 7 of 16

Noren CAPI Deployment v2.21.0
1.6.1. Library Compilation commands
[kambala@ current ~]$ g++ -O3 -std=c++17 -o NorenTestApi
reference_code/AppMain.cpp reference_code/cxxapi_client.cpp
-L lib/ -lNorenApi_cxxC_o -pthread -L /home/kambala/LIBS/ -lprotobuf -lcryptopp
-lcrypto -lcurl -I include/
If the error is related to lto use the below command to compile
[kambala@ current ~]$ g++ -O3 -std=c++17 -fno-lto -no-pie -o NorenTestApi
reference_code/AppMain.cpp reference_code/cxxapi_client.cpp
-L lib/ -lNorenApi_cxxC_o -pthread -L /home/kambala/LIBS/ -lprotobuf -lcryptopp
-lcrypto -lcurl -I include/
1.6.2. How to setup Export commands
[kambala@ current~]
export LD_LIBRARY_PATH=/home/kambala/LIBS:/usr/local/lib64:/usr/local/lib
[kambala@ current ~]export COZY_LICENSE_FILE_PATH=/home/kambala/LIC/
[kambala@ current ~]export COZY_LOGGER_LOG_TYPE=1
1.6.3. How to run the exe
[kambala@ current ~]./NorenTestApi NorenCApiConfigSample.xml >
/home/kambala/LOGS/Test20240504.log
1.7 CAPI Package Structure
● CHANGELOG - A text file that records the release history, bug fixes,
enhancements, and version updates of the Noren CAPI package.
● doc/ - Contains deployment documentation and Noren CAPI usage guides.
● Docker/ - Contains Docker-related files. This folder can be used to create a
Docker image, with detailed steps provided in the README.md inside the
Docker folder.
● include/ - Contains header files and control structures to support multiple variants
of CAPI for different business flows:
○ cxxapi_client.hpp : the virtual functions which are derived as per the user
Confidential [External] - Kambala Solutions Private Limited 8 of 16

Noren CAPI Deployment v2.21.0
implementation and the corresponding response callbacks gets triggered
on initiating API request
○ noren_cpp_data_structs.h : This file includes all the headers and request
definitions and all the virtual functions with respect to API features.
○ Control.begin : Contains the common functional APIs.
○ Control.gen : Contains APIs applicable to few variants.
○ Control.min : Contains only the bare minimum APIs required by a single
variant.
○ Control.end : Contains only the closing braces.
○ noren_cpp_api.h :This file contains all the headers files.
● lib/ - Contains the precompiled libraries required for API usage.
● reference_code - Contains example source files:
○ AppMain.cpp : A sample file which demonstrates the usage of all the API
○ cxxapi_client.cpp : Demonstrates APIs virtual call back responses.
1.8 Set up for RHEL9 environment inside the Docker container.
If deploying CAPI in a Docker container, refer to the Docker/ folder provided within the
Noren CAPI Lib package. It contains README.md file with detailed instructions to build
the Docker image. This setup ensures all necessary binaries, libraries, configuration
files, and license details are correctly copied and deployed within the Docker container.
Note this for Docker check:
cat /proc/1/sched | head -n 1
cat /proc/self/cgroup |grep devices | egrep 'docker|kubepods'
This command helps to identify if the current process is running within a Docker
container or other pod by checking its cgroup membership. If it finds entries containing
"docker" ,it's likely running inside docker container environments else other environment.
1.9 Steps for Deployment with screenshot
● Goto the specified path and untar the package.
● The NOREN_LIB_API folder structure will be displayed.
● In doc folder you will find the latest Deployment_Noren_CAPI document
● within include folder, you will find the structures used for API calls.
Confidential [External] - Kambala Solutions Private Limited 9 of 16

Noren CAPI Deployment v2.21.0
● The reference_code folder contains AppMain.cpp, a sample file with all API calls,
and cxxapi_client.cpp which includes API call responses.
● Compile the exe using the command given in the deployment document
● After compilation,before running executable
○ Use the command export COZY_LOGGER_LOG_TYPE=1
○ If you are using CAPI key ensure that in AppMain.cpp, CNorenControl is
set to true for API key usage.
○ Then locate the CAPI key path and export it to COZY_LICENSE_FILE_PATH
○ export
COZY_LICENSE_FILE_PATH=/home/kambala/KSPL/COZY_LIC_FILES
● Now, run the API using a compiled exe and configuration file.
● when 1 is selected, all the API calls will be displayed.
Confidential [External] - Kambala Solutions Private Limited 10 of 16

Noren CAPI Deployment v2.21.0
Confidential [External] - Kambala Solutions Private Limited 11 of 16

Noren CAPI Deployment v2.21.0
2 Strategic Instance Segmentation for API High-Performance
To guarantee millisecond execution even during peak volatility, we use Functional
Isolation.
By giving high-frequency trades their own dedicated "Fast Lane," we ensure that critical
orders are never stuck in a queue behind background data requests.
This eliminates internal congestion and keeps your most important transactions moving
at the speed of the market.
2.1 The Multi-Tier Architecture
2.1.1. The Transactional "Fast Lane" (Critical) Focusing on Core Trading Actions.
● Operations: Placing, modifying, and canceling orders (Normal, AMO, GTT) + Real-
time Margin checks.
● Business Goal: Zero-delay execution. By isolating this tier, we ensure that
"Buy/Sell" orders are processed instantly, even during peak market volatility.
2.1.2. The Real-Time "Streaming Lane" (High Volume) Focusing on Live Market
Updates.
● Operations: Order & Trade Book updates, Position tracking, and Recovery syncs.
● Business Goal: Continuous visibility. This tier handles the massive "upstream"
data flow of market updates without putting a load on the order placement
engine.
2.1.3. The Informational "Service Lane" (General Purpose) Focusing Account &
Metadata.
● Operations: RMS Limits, Scrip Details (Master Data), and Alert Messages.
● Business Goal: Heavy-lift efficiency. Large data payloads (like downloading a full
instrument list) stay in this lane so they don't consume the memory or bandwidth
needed for active trading.
2.2 Key Technical Advantages
Confidential [External] - Kambala Solutions Private Limited 12 of 16

Noren CAPI Deployment v2.21.0
● Zero "Order Lag": By separating "Writes" (Placing an order) from "Reads"
(Checking scrip details), we eliminate resource competition. Your order engine
stays fast because it isn't waiting on a database to finish fetching a long list of
alerts.
● Volatilty-Ready Scaling: During a market crash or surge, Streaming Lane traffic
explodes. With this setup, you can scale your streaming servers without needing
to touch or risk the stability of your Order Placement servers.
Bulletproof Reliability: If the "Service Lane" slows down due to a heavy data query, it acts
as a "Circuit Breaker." The user might see a slight delay on receiving their Limits setting,
but their ability to exit a position or place a trade remains unaffected.
Confidential [External] - Kambala Solutions Private Limited 13 of 16

Noren CAPI Deployment v2.21.0
3 Config-file Content
(NorenCApiConfigSample.xml)
<root>
<Client_Name>APITestl@KSPL</Client_Name>
<IP>
<ip_address>uat.kambala.co.in</ip_address>
<ip_port>56001</ip_port>
</IP>
<License>
<address_port>tcp://uat.kambala.co.in:5600</address_port>
</License>
<Broker>
<ord_broker>ORDERC</ord_broker>
<req_broker>REQUESTC</req_broker>
<feed_broker>FEEDC</feed_broker>
</Broker>
<DisConn>
<KeepAliveMode>1</KeepAliveMode>
<KeepAliveIdleTimeout>5</KeepAliveIdleTimeout>
<ProbeCount>2</ProbeCount>
<ProbeInterval>5</ProbeInterval>
<UserTimeout>14990</UserTimeout>
</DisConn>
</root>
The following configurations control the disconnections in CAPI:
1) KeepAliveMode - indicates that idle-mode monitoring is enabled.
2) KeepAliveIdleTimeout - defines the idle time (in seconds) after which CAPI initiates
the first handshake attempt.
3) ProbeCount - specifies the number of handshake probes to be sent
4) ProbeInterval - sets the interval (in seconds) between each probe attempt.
5) UserTimeout - represents the maximum time (in milliseconds) within which, if no
Confidential [External] - Kambala Solutions Private Limited 14 of 16

Noren CAPI Deployment v2.21.0
response is received, CAPI will trigger a disconnect callback.
Note: Unique Client_Name to be for every instance.
Confidential [External] - Kambala Solutions Private Limited 15 of 16

Noren CAPI Deployment v2.21.0
4 Home License Server Connectivity/Product Verification using
Telnet
To verify the connectivity of a License hosted server, use the below command
telnet lic.kambala.co.in 56008
telnet lic.kambala.co.in 443 -> SSL [TLSv1.3]
● A successful connection indicates that the server is reachable and accepting
connection on a specific port
● A Failure suggests, server unavailability or incorrect port configuration or other
potential issues.
To check specific GCC version (e.g, gcc-13), use following command in terminal
gcc-13 --version
Confidential [External] - Kambala Solutions Private Limited 16 of 16

