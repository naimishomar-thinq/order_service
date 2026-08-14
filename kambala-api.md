# KAMBALA 

**Orders,Positions, and Holdings API  v2.20.2** 

#### Proprietary Notice 

This document is the property of Kambala Solutions Private Ltd. In exchange for receiving this document, the recipient agrees to keep all information contained in it confidential and not to duplicate or otherwise make it available to anyone outside the group who will be evaluating its contents, with the exception of any information that was already known to the recipient before it was provided by Kambala Solutions Private Ltd. or that becomes publicly known. 

Reproduction, distribution, or transmission in any form without prior written consent of Kambala Solutions Private Limited is prohibited. Unauthorized use may lead to legal action. 

Henceforth, Kambala Solutions Private Ltd. will also be referred as KSPL for all extent and usage in this document. 

|Document Name|Orders, Positions and Holdings API|
|---|---|
|Document Code|KSPL_Orders_Positions_and_Holdings_API_001|
|Document Information|API used to fetch order information, position details, and holdings for user<br>accounts.|
|Version|v2.20.2|
|Owner|KSPL IT|
|Classifcation|Confdential [External]|



Confidential [External] - Kambala Solutions Private Limited 

2 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

#### Document Version History 

|**Version**|**Date**|**Author**|**Changes**|**Approved By**|
|---|---|---|---|---|
|v2.20.2|Apr 27, 2026|Jyothi|- Account Type Field added in GetUserProfle<br>API.<br>- ModifyEquitySipOrder input feld cleanup.|Rohith|
|v2.20.0|Mar 11, 2026|Jyothi|- Addition of new felds in tsRmsLimits<br>Structure.<br>- Differentiating acType for GTT and OCO<br>Orders in GTTUpdates.|Rohith|
|v2.19.1|Feb 19, 2026|Jyothi|- TriggerTime added in ThresholdAlertParams<br>structure.<br>- New API request GetDprThresholdDetails<br>added.<br>- New feld lValidityTime added in all GTT<br>related APIs.<br>- Added Pause Field in GetEquitySipOrder and<br>GetEquitySipOrderAcct APIs.<br>- New API request GetEquitySipExpiredOrder<br>added.<br>- GetOrderMargin2 memory issue fx.<br>- GetAllDprThresholdAlerts,<br>GetISINDprThresholdAlerts added.<br>- string comparison optimization.<br>- Disabled Order Throttle validation for CAPI<br>Library integration .|Rohith|
|v2.19.0|Jan 06, 2026|Jyothi|-  DPRThresholdAlert subscribe added.<br>-  New API request GetMaxBlockAmount<br>added.<br>-  New felds added in GetBrokerage API.<br>- clearingcharges removed from<br>sBrokerageRespParams.|Rohith|
|v2.18.1|Feb 19, 2026|Jyothi|-  OrderMargin2 buffer buildup fx.|Rohith|
|v2.18.0|Dec 11, 2025|Jyothi|Added new Field acExchUsrId in Placeorder<br>request|Rohith|



Confidential [External] - Kambala Solutions Private Limited 

3 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|v2.17.0|Nov 25, 2025|Jyothi|New library for logs.|Rohith|
|---|---|---|---|---|
|v2.16.1|Sep 10, 2025|Jyothi|- EntityCancelOrder added.<br>- GetOrderMargin callback bug fx.<br>- GetPendingWithdrawFunds function name<br>changed to         GetWithdrawFundsReport.|Rohith|
|v2.16.0|Sep 01, 2025|Jyothi|- CancelWithdrawFunds,<br>GetPendingWithdrawFunds,<br>PayoutStatusVerify added.<br>- iLocationId added.<br>- SqrOffEntity added.<br>- additional felds added in tsOrderParams,<br>tsOrderUpdate,tsFillReport structure.<br>- GetOrderNumberByGui added.<br>- GetOrderMargin2 callback bug fx.|Rohith|



Confidential [External] - Kambala Solutions Private Limited 

4 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

### **Table of Contents** 

|1         INTRODUCTION................................................................................................8|
|---|
|2         GENERAL GUIDELINES.....................................................................................9|
|2.1 COMPILING & LINKING....................................................................................9|
|2.2 PRAGMA PACK................................................................................................9|
|2.3 SYSTEM CONFIGURATION..............................................................................9|
|2.4 APPLICATION VERSION.................................................................................10|
|3         INITIALIZE & LOGIN........................................................................................11|
|3.1 NOREN INITIALIZE.........................................................................................11|
|3.2 REQUEST NAME............................................................................................11|
|4         ORDER CALLS.................................................................................................12|
|4.1 ORDER PARAMETERS....................................................................................12|
|4.2 EXECUTION/FILL REPORT.............................................................................14|
|5         API CALLS.......................................................................................................16|
|5.1 LOGIN REQUEST............................................................................................16|
|5.2 ORDER ADMIN SUBSCRIBE............................................................................16|
|5.3 ORDER ADMIN UNSUBSCRIBE.......................................................................17|
|5.4 PLACE ORDER...............................................................................................17|
|5.5 MODIFY ORDER.............................................................................................19|
|5.6 CANCEL ORDER............................................................................................20|
|5.7 PLACE AFTER MARKET ORDER (AMO)..........................................................21|
|5.8 MODIFY AFTER MARKET ORDER...................................................................22|
|5.9 PLACE MULTI LEGGED ORDER.......................................................................23|
|5.10 PLACE AFTER MARKET MULTI LEGGED ORDER.............................................25|
|5.11 EXIT COVER ORDER......................................................................................27|
|5.12 EXIT BRACKET ORDER...................................................................................27|
|5.13 ORDER HISTORY...........................................................................................28|
|5.14 GET ORDER...................................................................................................28|
|5.15 GET ORDER FOR ACCOUNT...........................................................................28|
|5.16 GET ALL ORDER............................................................................................29|
|5.17 TRADE HISTORY............................................................................................30|
|5.18 TRADE HISTORY FOR ACCOUNT...................................................................31|
|5.19 ALL TRADE HISTORY.....................................................................................31|
|5.20 TRADE ENHANCEMENT SUBSCRIBE.............................................................32|
|5.21 TRADE ENHANCEMENT UNSUBSCRIBE.........................................................33|
|5.22 GET AMO STATUS.........................................................................................33|



Confidential [External] - Kambala Solutions Private Limited 

5 of  94 

#### **Orders,Positions, and Holdings API  v2.20.2** 

|5.23 GET EXTERNAL REMARKS............................................................................34|
|---|
|5.24 GET ORDER NUMBER....................................................................................34|
|5.25 GET ORDER NUMBER BY GUI.........................................................................35|
|5.26 REGENERATE COVER ORDER.........................................................................35|
|5.27 REGENERATE BRACKET ORDER....................................................................36|
|5.28 GET POSITIONS.............................................................................................36|
|5.29 GET ALL POSITIONS......................................................................................38|
|5.30 PARTIAL POSITION CONVERSION.................................................................39|
|5.31 GET POSITION CONVERSION........................................................................40|
|5.32 POSITION ADMIN SUBSCRIBE.......................................................................40|
|5.33 POSITION ADMIN UNSUBSCRIBE..................................................................41|
|5.34 VIEW HOLDINGS...........................................................................................41|
|5.35 ADD HOLDINGS.............................................................................................41|
|5.36 ADD T1 HOLDINGS........................................................................................43|
|5.37 MODIFY HOLDINGS.......................................................................................44|
|5.38 SUBSCRIBE POSITION CONVERSION.............................................................46|
|5.39 UNSUBSCRIBE POSITION CONVERSION........................................................46|
|5.40 PUBLISH ABS ISIN HOLDINGS.......................................................................46|
|5.41 HOLDINGS UPDATE SUBSCRIBE....................................................................48|
|5.42 HOLDINGS UPDATE UNSUBSCRIBE...............................................................48|
|5.43 GET VERSION...............................................................................................48|
|5.44 GET ERROR DESCRIPTION.............................................................................48|
|5.45 CALL BACK ERROR........................................................................................48|
|5.46 SET LOG WRITING.........................................................................................49|
|5.47 SHUTDOWN CONTROL..................................................................................50|
|6         BROKER CONNECTION STATUS....................................................................51|
|6.1 ORDER CHANNEL BROKER............................................................................51|
|6.2 REQUEST CHANNEL BROKER........................................................................51|
|6.3 FEED CHANNEL BROKER...............................................................................51|
|7         ANNEXURE......................................................................................................52|
|7.1 PLACE ORDER..............................................................................................52|
|7.2 MODIFY ORDER.............................................................................................55|
|7.3 CANCEL ORDER............................................................................................55|
|7.4 ORDER QTY...................................................................................................56|
|7.5 CUSTOMER FIRM...........................................................................................56|
|7.6 ORDER SOURCE TYPE...................................................................................56|
|7.7 PRODUCT TYPE.............................................................................................57|
|7.8 SEGMENT VALUES........................................................................................57|



Confidential [External] - Kambala Solutions Private Limited 

6 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|7.9|EXCHANGE VALUES......................................................................................58|
|---|---|
|7.10|ORDER TYPE VALUES....................................................................................59|
|7.11|SNO ORDER TYPE VALUES............................................................................59|
|7.12|EXCHANGE TYPES AND SUPPORTED ORDER TYPES....................................59|
|7.13|EXCHANGE TYPES AND SUPPORTED ORDER DURATIONS............................60|
|7.14|ORDER STATUS............................................................................................60|
|7.15|REPORT TYPE...............................................................................................61|
|7.16|ORDER STATUS AND REPORT TYPE OVERVIEW............................................62|
|7.17|DEFAULT VALUES..........................................................................................64|
|7.18|UNSUBSCRIPTION FIELD DESCRIPTION........................................................64|
|7.19|tsOrderParams MANDATORY FIELDS.............................................................64|
|7.20|tsModOrderParams MANDATORY FIELDS......................................................68|
|7.21|CANCEL ORDER MANDATORY FIELDS...........................................................70|
|7.22|tsOrderUpdate..............................................................................................71|
|7.23|tsMultiLegParams MANDATORY FIELDS........................................................73|
|7.24|tsAddHoldings Mandatory Field.....................................................................75|
|7.25|tsModHoldings MANDATORY FIELDS............................................................77|
|7.26|tsAbsIsinHoldings MANDATORY FIELDS............................................................|
||78|
|7.27|tsViewHoldings Structure..............................................................................79|
|7.28|ERROR CODE AND ERROR DESCRIPTION......................................................81|
|7.29|tsCallbackError PARAMETERS.......................................................................82|
|7.30|API REQUEST AND CORRESPONDING API CALL............................................82|
|8|TIMESTAMP ADJUSTMENT RULE ................................................................88|
|9|APPLICABLE LOCATION ID............................................................................89|
|10|Strategic Instance Segmentation for API High-Performance .....................91|
|10.1|The Multi-Tier Architecture...........................................................................91|
|10.2|Key Technical Advantages.............................................................................91|
|11|Note: ...............................................................................................................93|
|12|Noren Confguration XML fle content ..........................................................94|



Confidential [External] - Kambala Solutions Private Limited 

7 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

## **1 INTRODUCTION** 

Kambala Solutions is a solution oriented firm indulged in serving financial organizations with innovative products and services. We understand the new challenges and obstacles which are continuously arising for businesses with rapid advances in technology and environment, they could only be tackled with efficient and effective approaches. We have expertise in building high throughput, low latency distributed applications that can support a large concurrent user base. 

We have the necessary knowledge on Order Management System (OMS) Product development with scalable distributed architecture, with our industry know-how and process expertise, we shall help to implement turnkey industry solutions, platforms and processes. Providing services to enable Order Execution, Algo Trading, Exchange connectivity and Risk Mitigation. Together, they combine to accelerate your transformation to a more agile enterprise. 

NOREN CPP API is an interface to the services provided by Noren market data and trading infrastructure. This infrastructure builds the bridge between Noren OMS and the multiple exchange market data and trade routing interfaces with the additional goals of minimizing latency and providing extreme simplicity. The infrastructure implements fault tolerance, normalization, state recovery and load balancing allowing client applications to focus only on trading. 

Confidential [External] - Kambala Solutions Private Limited 

8 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

## **2 GENERAL GUIDELINES** 

### **2.1 COMPILING & LINKING** 

#### 2.1.1. COMPILING 

This application requires **noren_cpp_api** library to compile and needs to include the header file (i.e. noren_cpp_api.h) from the noren_cpp_api package. 

#### 2.1.2. LINKING UNDER LINUX 

To build an application under Linux, you will need to link with the following library: 

#### **-lNorenApi_cxxC_o    (libNorenApi_cxxC_o.a)** 

### **2.2 PRAGMA PACK** 

Pragma pack has not been used for any structures. If you have used the pragma pack in your application, please make sure you have closed (i.e. pop). Note: Default pragma pack (4 for 64 bit machine). 

### **2.3 SYSTEM CONFIGURATION** 

It is a systems engineering process for establishing and maintaining consistency of a product's performance, functional, and physical attributes with its requirements, design, and operational information throughout. 

#### **Ubuntu 22.04.3 LTS** 

- **g++ version 13.1.0 [C++ Compiler] ldd version 2.35 [GNU Library]** 

- **ld version 2.38 [GNU Linker] as version 2.38 [GNU Assembler]** 

**Red Hat Enterprise Linux 9.3 (Plow)** 

- **g++ version 13.1.0 [C++ Compiler]** 

- **ldd version 2.34 [GNU Library]** 

- **ld version 2.35.2-42.el9 [GNU Linker]** 

- **as version 2.35.2-42.el9 [GNU Assembler]** 

Confidential [External] - Kambala Solutions Private Limited 

9 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

### **2.4 APPLICATION VERSION** 

**<mark>v2.20.2</mark>** [LibNorenApi_Sample Documented based on mentioned version] 

Confidential [External] - Kambala Solutions Private Limited 

10 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

## **3 INITIALIZE & LOGIN** 

### **3.1 NOREN INITIALIZE** 

To establish a connection with the Noren server, the application must be equipped with connection parameters. This entails preparing a "norenclient.xml" file within the application directory, containing the necessary configuration details. 

The validity of the connection is ensured through the IsValid() function, which returns true upon successful connection and false otherwise. Subsequent to connection establishment, clients can execute their startup logic by invoking the CNorenClientStartUp function. 

Any field in structure will be set to its default value respective to its datatype. 

- Ex: For int16_t / **short , SHRT_MIN** -(2^15) which equals -32768 

   - For int32_t / **int , INT_MIN** -(2^31) which equals −2,147,483,648 

   - For int64_t / **long, LONG_MIN** -(2^63) which equals −9,223,372,036,854,775,808 

   - For **double, DBL_MIN** ( 2.22507 x 10-308 ) which equals 2.22507e-308 

   - For **Boolean** , assigned to **FALSE** 

   - For **pointer** , assigned to **NULLPTR** 

### **3.2 REQUEST NAME** 

CNorenControl(CNorenClient * pNorenClient, 

char * pFilePath, 

bool   bIsApiKey); 

Note: The CNorenControl object is initialized with a pointer to a CNorenClient object, allowing interaction with the Noren system. The second parameter specifies the path to an XML file containing connection parameters. By default, the third parameter is set to false, indicating retrieval of a LIC CODE; however, setting it to true prompts retrieval of a CAPI.key from a designated location. 

#### **For Example:** 

pNorenControl = new CNorenControl(pNorenClient,"/home/~/norenclient.xml",true); 

#### **Response Routine:** 

int CNorenClientStartUp(CNorenControl* pCNorenControl); 

Confidential [External] - Kambala Solutions Private Limited 

11 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

## **4 ORDER CALLS** 

### **4.1 ORDER PARAMETERS** 

#### 4.1.1. **INPUT VALUES** 

#### 4.1.1.1 **Market Types** 

API Support NORMAL market as of now. 

#### 4.1.1.2 **Exchange Values** 

Retrieved by get exchanges call. Refer table 1. 

#### 4.1.1.3 **Order Type Values** 

Refer table 2. 

Refer table 3 for supported order types of different exchanges. 

#### 4.1.1.4 **Transaction Type** 

- Buy B 

- Sell S 

#### 4.1.1.5 **Transaction Type for NSLB/BSLB** 

- Buy ○ Borrow B 

   - Recall C 

- Sell 

   - Lend S 

   - ○ Repay P 

#### 4.1.1.6 **Product Code** 

- Normal: M 

- Margin trading: I 

- Delivery: C 

Confidential [External] - Kambala Solutions Private Limited 

12 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

#### 4.1.1.7 **Order Duration** 

- Day orders: DAY 

- IOC orders: IOC 

Refer <u>table 4</u> for supported order duration of different exchanges. 

#### 4.1.1.8 **Customer Firm** 

- C for customer orders 

- P for Firm/prop orders 

#### 4.1.1.9 **Trading Symbol** 

- Got from get symbol call 

#### 4.1.1.10 **Price/Trigger Price** 

Should be specified in terms of paisa. 

#### 4.1.1.11 **Price Conversion Formula for CAPI** 

While sending price in rupees through CAPI, it is important to ensure the conversion to paise, using below formula. 

Price Field x  (Multiplier x (pow 10^ PricePrecision))  = field derive value 

- Price Field: This field is used to enter the price in rupees. 

- Multiplier : The value that will be multiplied with the price in rupees. 

- Power of 10 raised to the PricePrecision: The PricePrecision determines the number of decimal places to consider in the calculation. 

- Field Derived Value:  the result will display the price in paise. 

#### 4.1.1.12 **GUI Order Id/GUI Original Order ID** 

Can have any user specified values, if not essential need to send default value as string NULL. 

#### 4.1.1.13 **Noren Order Number** 

This is a number generated by Noren system (OMS) on placing new order request. 

Confidential [External] - Kambala Solutions Private Limited 

13 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

#### 4.1.1.14 **Kid ID** 

This is an ID generated by Noren system (OMS) for each update of the same order. It starts with 1 for new order and then increments by 1 for each modify and cancel order. 

### **4.2 EXECUTION/FILL REPORT** 

#### 4.2.1. **Average Trade Price** 

This field contains the average price of all the trades in a security 

#### 4.2.2. **Filled Shares** 

- Total filled/traded shares for the order. 

#### 4.2.3. **Order Status** 

- Current order status for the order. 

- Refer table 5. 

#### 4.2.4. **Report Type** 

- Current report type for the order. 

- Refer table 6. 

#### 4.2.5. **Exchange Time** 

Order receipt time from exchange, format is “dd-MMM-YYYY hh:mm:ss”. 

#### 4.2.6. **Exchange Order Update Time** 

Order update time from exchange, epoch format. 

#### 4.2.7. **Noren Update Time** 

Order update time by Noren system, format is “dd-MMM-YYYY hh:mm:ss”. 

#### 4.2.8. **Rejection Reason** 

Confidential [External] - Kambala Solutions Private Limited 

14 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

Rejection reason would be populated in this field for rejected orders, or else empty. 

#### 4.2.9. **Rejection By** 

Indicates applicable process for rejection. It can be from 

- 

- 1. ORA Order validator - 

- 2. SAF OMS - 

- 3. YEL Exchange Adapter - 

- 4. RED RMS - 

- 5. PRE-RED RMS - 

- 6. EXCH Exchange 

#### 4.2.10. **Fill Size** 

Fill size will be in lots. 

#### 4.2.11. **Fill Price** 

Trade price in paisa for the trade. 

#### 4.2.12. **Fill Date Time** 

Trade date time for the trade in format “dd-MMM-YYYY hh:mm:ss”. 

#### 4.2.13. **Fill ID** 

Trade ID as sent by exchange. 

Confidential [External] - Kambala Solutions Private Limited 

15 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

## **5 API CALLS** 

### **5.1 LOGIN REQUEST** 

#### **[connects to Request Broker]** 

To login the following function & parameters need to be populated. pEchoBackData is callback object for the clients. 

**Function name :** int Admin_Login(void * pEchoBackData, 

char * pcAdminUser, 

char * pcAdminPassword); //All function params are mandatory 

Return -1 if connections are not established properly, else return 0 on success. 

#### **Response Routine :** 

int LoginResponse(void * pEchoBackData, 

tsLoginRespParams * pOrderParams ); 

Note: Every instance requires unique AdminUserId to login. Don't use the same AdminUserId to run the application simultaneously. 

### **5.2 ORDER ADMIN SUBSCRIBE** 

#### **[connects to Order Broker]** 

Sends a subscription to Noren system (OMS) to subscribe for the product wise order updates. In response execution reports will give order updates , fill reports or multi-leg order updates. 

**Function name:** int OrderAdminSubscribe(void * pEchoBackData, 

char * pProduct = NULL); 

#### **Response Routine:** 

FillReport: 

When any traded entry is received from the exchange, API will  callback  FillReport ViewHoldings 

note: even OrderUpdate will be called simultaneously. 

int FillReport(tsFillReport* pFillReport); 

OrderUpdate:   int OrderUpdate(tsOrderUpdate* pOrderUpdate); 

MultiLegOrderUpdate:  For Orders placed with OrderType as DS / 2L-IOC/ 3L-IOC int MultiLegOrderUpdate(tsOrderUpdate* pOrderUpdate, 

tsMultiLegUpdate* pMultiLegUpdate); 

Confidential [External] - Kambala Solutions Private Limited 

16 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

#### 5.2.1. **Code Snippet :** 

Sample 1:If the product is given as NULL, it will subscribe for all the products. 

1 pNorenControl->OrderAdminSubscribe((char*)"pEchoBackData", nullptr); 

Sample 2:If the product is given as 'M',it will subscribe for the specific product. 

1 pNorenControl->OrderAdminSubscribe((char*)"pEchoBackData", (char*)"M"); 

### **5.3 ORDER ADMIN UNSUBSCRIBE** 

#### **[connects to Order Broker]** 

Removes the subscription of exchange wise order updates from the Noren system (OMS). 

#### **Function name:** 

int OrderAdminUnSubscribe(void * pEchoBackData, 

char * pProduct = NULL); 

#### **Response Routine:** 

int OrderAdminUnSubscribeResponse(void * pEchoBackData, 

char * pStatus); // pStatus Description 

#### 5.3.1. **Code Snippet :** 

1 pNorenControl->OrderAdminUnSubscribe((char*)"pEchoBackData",nullptr); 

### **5.4 PLACE ORDER** 

#### **[connects to Order Broker]** 

To place order the following function & parameters need to be populated. <u>tsOrderParams required feld</u> 

**Function name:** int PlaceOrder(void * pEchoBackData, 

tsOrderParams * pOrderParams, 

char * pcInvUser );// All function params are mandatory 

Confidential [External] - Kambala Solutions Private Limited 

17 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

#### **Response Routine :** 

int PutOrderResponse(void* pEchoBackData, 

char* pNorenOrd, 

char* pGuiOrdId, 

char* pReqStatus, 

char* pRejReason, 

char* pExternalRemarks, 

char* pInvUser); 

#### 5.4.1. **Code Snippet :** 

- 1 tsOrderParams oPlaceOrder; 

- <mark>2 memset(&oPlaceOrder, 0, sizeof(tsOrderParams));</mark> 

- 

- <mark>3 oPlaceOrder.acTrdSymbol = (char*)"INFY EQ"; //Get from get Symbol call</mark> 

- <mark>4 oPlaceOrder.acExchSeg = (char*)"NSE";</mark> 

- <mark>5 oPlaceOrder.acTransType = (char*)"B";</mark> 

- <mark>6 oPlaceOrder.acOrderType = (char*)"LMT";</mark> 

- <mark>7 oPlaceOrder.acProduct = (char*)"I";</mark> 

- <mark>8 oPlaceOrder.acOrdDuration = (char*)"DAY";</mark> 

- <mark>9 oPlaceOrder.acAccountId = InvuserID;</mark> 

- <mark>10 oPlaceOrder.acUser = InvuserID;</mark> 

<mark>11 oPlaceOrder.acCustomerFirm = (char*)"C";</mark> 

<mark>12 oPlaceOrder.acOrdSrc = (char*)"CPPAPI";</mark> 

<mark>13 oPlaceOrder.lQuantity = 25;</mark> 

<mark>14 oPlaceOrder.lDiscQuantity = 25;</mark> 

<mark>15 oPlaceOrder.dPrice = 140000.00;</mark> 

- <mark>16 oPlaceOrder.acGuiOrdId = (char*)"ABC123"; // unique character must be assigned</mark> 

<mark>17 oPlaceOrder.acExternalRemarks =(char*)"123JUNK";</mark> 

- 18 pNorenControl->PlaceOrder((char*)"pEchoBackData", &oPlaceOrder, InvuserID); 

Note: If the Product is H (i.e Cover Order) then it must include the BookLossPrice and If the product is B ( i.e Bracket Order) then it must include both BookLossPrice and BookProfitPrice. 

Confidential [External] - Kambala Solutions Private Limited 

18 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

### **5.5 MODIFY ORDER** 

#### **[connects to Order Broker]** 

To modify order the following function & parameters need to be populated. <u>tsModOrderParams required feld</u> 

#### **Function name:** 

int ModifyOrder(void * pEchoBackData, 

tsModOrderParams * pOrderParams, 

char * pcInvUser); // All function params are mandatory 

#### **Response Routine :** 

int ModifyOrderResponse(void* pEchoBackData, 

char* pNorenOrd, char* pGuiOrdId, char* pReqStatus, 

char* pRejReason, 

char* pExternalRemarks, 

char* pInvUser); 

#### 5.5.1. **Code Snippet :** 

- 1 tsModOrderParams oModOder; 

- <mark>2 memset(&oModOder, 0, sizeof(tsModOrderParams));</mark> 

- <mark>3 oModOder.acNorenOrdNum = (char*)"25091900001320";  //OrderNumber get generated after placing an order</mark> 

- <mark>4 oModOder.acOrderType = (char*)"LMT";</mark> 

- <mark>5 oModOder.acOrdDuration = (char*)"DAY";</mark> 

- <mark>6 oModOder.lQuantity = 300;</mark> 

- <mark>7 oModOder.dPrice = 15000;</mark> 

- <mark>8 oModOder.acOrdSrc = (char*)"CPPAPI";</mark> 

- <mark>9 oModOder.acGuiOrdId = (char*)"ABC1234"; // unique character must be assigned</mark> 

- <mark>10 oModOder.acGuiOrgOrdId = (char*)"ABC123"; // previously assigned value of GuiOrdId</mark> 

<mark>11 oModOder.acExternalRemarks =(char*)"123JUNK";</mark> 

12 pNorenControl->ModifyOrder((char*)"pEchoBackData", &oModOder, InvuserID); 

Confidential [External] - Kambala Solutions Private Limited 

19 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

Note: If the Product is H (i.e Cover Order) then it must include the BookLossPrice and If the product is B ( i.e Bracket Order) then it must include both BookLossPrice and BookProfitPrice. 

### **5.6 CANCEL ORDER** 

#### **[connects to Order Broker]** 

To cancel order the following function & parameters need to be populated. <u>Required Params</u> 

#### **Function name:** 

int CancelOrder(void *pEchoBackData, 

tsCanOrderParams *pOrderParams, 

char *pcInvUser); 

#### **Response Routine :** 

int CancelOrderResponse(void* pEchoBackData, 

char* pNorenOrd, 

char* pGuiOrdId, 

char* pReqStatus, 

char* pRejReason, 

char* pExternalRemarks, 

char* pInvUser ); 

Note: 

Quantity to Fill / Order Qty - This is the total qty to be filled for the order. 

Its Open Qty/Pending Qty plus Filled Shares (cumulative for the order) for the order. <mark>For new order flled shares will always be 0.</mark> 

#### 5.6.1. **Code Snippet :** 

- 1 tsCanOrderParams oCanOder; 

- <mark>2 memset(&oCanOder, 0, sizeof(tsCanOrderParams));</mark> 

- <mark>3 oCanOder.acNorenOrdNum = (char*)"25091900001320"; //OrderNumber get</mark> 

   - <mark>generated after placing an order</mark> 

- <mark>4 oCanOder.acOrdSrc = (char*)"CPPAPI";</mark> 

- <mark>5 oCanOder.acGuiOrdId = (char*)"ABC12345"; // unique character must be assigned</mark> 

- 6 <mark>oCanOder.acGuiOrgOrdId = (char*)</mark> " <mark>ABC1234</mark> " <mark>;   // previously</mark> 

Confidential [External] - Kambala Solutions Private Limited 

20 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

<mark>assigned value of GuiOrdId</mark> 

- <mark>7 oCanOder.acExternalRemarks =(char*)"123JUNK";</mark> 

- <mark>8 pNorenControl->CancelOrder((char*)"pEchoBackData",&oCanOder,</mark> 9 InvuserID); 

### **5.7 PLACE AFTER MARKET ORDER (AMO)** 

#### **[connects to Order Broker]** 

<u>tsOrderParams required felds</u> 

#### **Function name :** 

PlaceAfterMktOrder(void * pEchoBackData, 

tsOrderParams * pOrderParams, char * pInvUser ); 

**Response Routine :** 

int AfterMktOrderResponse(void * pEchoBackData, 

char * pNorenOrd, char * pGuiOrdId, char* pReqStatus, char* pRejReason, char* pExternalRemarks, char * pInvUser ); 

#### 5.7.1. **Code Snippet :** 

- 1 tsOrderParams oPlaceOrder; 

- 

- <mark>2 oPlaceOrder.acTrdSymbol = (char*)"INFY EQ";//Get from get</mark> 

   - <mark>Symbol call</mark> 

- <mark>3 oPlaceOrder.acExchSeg = (char*)"NSE";</mark> 

- <mark>4 oPlaceOrder.acTransType = (char*)"B";</mark> 

- <mark>5 oPlaceOrder.acOrderType = (char*)"LMT";</mark> 

- <mark>6 oPlaceOrder.acProduct =(char*)"M";</mark> 

- <mark>7 oPlaceOrder.acOrdDuration = (char*)"DAY";</mark> 

- <mark>8 oPlaceOrder.acAccountId = InvuserID;</mark> 

- <mark>9 oPlaceOrder.acUser = InvuserID;</mark> 10 oPlaceOrder.acCustomerFirm = (char*)"C"; 

Confidential [External] - Kambala Solutions Private Limited 

21 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

11 oPlaceOrder.lQuantity = 25; 

<mark>12 oPlaceOrder.lDiscQuantity = 25;</mark> 

<mark>13 oPlaceOrder.dPrice = 140000;</mark> 

<mark>14 oPlaceOrder.acOrdSrc = (char*)"CPPAPI";</mark> 

<mark>15 oPlaceOrder.acGuiOrdId = (char*)"ABC232"; // unique character must be assigned</mark> 

<mark>16 oPlaceOrder.acExternalRemarks = (char*)"JUNK0293";</mark> 

<mark>17 pNorenControl->PlaceAfterMktOrder((char*)"pEchoBackData",</mark> 

&oPlaceOrder,InvuserID); 

Note: Before placing AMO order, need to schedule amo start stop push timings , this will be one time setup for an exchange segment. 

### **5.8 MODIFY AFTER MARKET ORDER** 

#### **[connects to Order Broker]** 

<u>tsModOrderParams required felds</u> 

#### **Function name :** 

AfterMktModifyOrder(void * pEchoBackData, 

tsModOrderParams * pOrderParams, char * pInvUser ); 

#### **Response Routine :** 

int AfterMktModifyOrderResponse(void * pEchoBackData, 

char * pNorenOrd, char * pGuiOrdId, char* pReqStatus, char* pRejReason, char* pExternalRemarks, char * pInvUser ); 

#### 5.8.1. **Code Snippet :** 

- 1 tsModOrderParams oModOder; 

- <mark>2 oModOder.acNorenOrdNum=(char*)"24013000000242"; //OrderNumber get generated after placing an order</mark> 

- 3 oModOder.acOrderType =(char*)"LMT"; 

Confidential [External] - Kambala Solutions Private Limited 

22 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

- 4 oModOder.acOrdDuration = (char*)"DAY"; 

- <mark>5 oModOder.lQuantity =13;</mark> 

- <mark>6 oModOder.dPrice = 160000;</mark> 

- <mark>7 oModOder.acOrdSrc = (char*)"CPPAPI";</mark> 

- <mark>8 oModOder.acGuiOrdId =(char*)"ABC256";// unique character must be assigned</mark> 

- 9 <mark>oModOder.acGuiOrgOrdId = (char*)</mark> " <mark>ABC232</mark> " <mark>;// previously</mark> 

   - <mark>assigned value of GuiOrdId</mark> 

- 10 <mark>pNorenControl->AfterMktModifyOrder((char*)</mark> " <mark>pEchoBackData</mark> " <mark>,</mark> &oModOder,InvuserID); 

### **5.9 PLACE MULTI LEGGED ORDER** 

#### **[connects to Order Broker]** 

NOTE: Order duration should be “IOC”. <u>tsOrderParams required felds tsMultiLegParams required felds</u> 

Function name:  int PlaceMultiLegOrder(void * pEchoBackData, 

tsMultiLegParams * pMultiLegParams, tsOrderParams * pOrderParams, char * pInvUser); 

#### **Response Routine :** 

Same as that of PlaceOrder. 

**<mark>NOTE:</mark>** <mark>No modify for multi leg orders.</mark> 

#### 5.9.1. **Code Snippet :** 

Sample 1:Order Duration should be "IOC"  and for Order type "2L" 

- 1 tsMultiLegParams o2LMultiLegParams; 

- <mark>2 memset(&o2LMultiLegParams, 0, sizeof(tsMultiLegParams));</mark> 

- <mark>3 o2LOrderParams.acTrdSymbol = (char*)"ZEEL30JAN20F"; //Get from get Symbol call</mark> 

- <mark>4 o2LOrderParams.acExchSeg = (char*)"NFO";</mark> 

- <mark>5 o2LOrderParams.acTransType = (char*)"B";</mark> 

- 6 o2LOrderParams.acOrderType = (char*)"2L"; 

Confidential [External] - Kambala Solutions Private Limited 

23 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

- 7 o2LOrderParams.acProduct = (char*)"M"; 

- <mark>8 o2LOrderParams.acOrdDuration = (char*)"IOC";</mark> 

- <mark>9 o2LOrderParams.acAccountId = InvuserID;</mark> 

<mark>10 o2LOrderParams.acUser = InvuserID;</mark> 

<mark>11 o2LOrderParams.acCustomerFirm = (char*)"C";</mark> 

<mark>12 o2LOrderParams.lQuantity = 100;</mark> 

<mark>13 o2LOrderParams.dPrice = 10000;</mark> 

<mark>14 o2LOrderParams.acOrdSrc = (char*)"CPPAPI";</mark> 

<mark>15 o2LMultiLegParams.acTrdSymbol_Leg2 = (char*)"ZEEL27FEB20F"; //Get from get Symbol call</mark> 

<mark>16 o2LMultiLegParams.acTransType_Leg2 = (char*)"B";</mark> 

<mark>17 o2LMultiLegParams.lQuantity_Leg2 = 50;</mark> 

<mark>18 o2LMultiLegParams.dPrice_Leg2 = 10000;</mark> 

<mark>19 pNorenControl->PlaceMultiLegOrder((char*)"pEchoBackData",</mark> 

<mark>20 &o2LMultiLegParams,&o2LOrderParams,(char*)"JYOTHI");</mark> 

<mark>21 tsCanOrderParams oCanOder; // To cancel Multi legged Order</mark> 

<mark>22 memset(&oCanOder, 0, sizeof(tsCanOrderParams));</mark> 

<mark>23 oCanOder.acNorenOrdNum=(char*)"19111300000002";</mark> 

<mark>24 //OrderNumber get generated after placing an order</mark> 

<mark>25 oCanOder.acOrdSrc = (char*)"CPPAPI";</mark> 

26 pNorenControl->CancelOrder((char*)"pEchoBackData", &oCanOder,InvuserID); 

Sample 2: Order Duration should be "IOC"  and for Order type "3L" 

- 1 tsOrderParams o3LOrderParams; 

- <mark>2 memset(&o3LOrderParams, 0, sizeof(tsOrderParams));</mark> 

- <mark>3 tsMultiLegParams o3LMultiLegParams;</mark> 

- <mark>4 memset(&o3LMultiLegParams, 0, sizeof(tsMultiLegParams));</mark> 

- <mark>5 o3LOrderParams.acTrdSymbol = (char*)"ZEEL30JAN20F";</mark> 

- <mark>6 //Get from get Symbol call</mark> 

- <mark>7 o3LOrderParams.acExchSeg = (char*)"NFO";</mark> 

- <mark>8 o3LOrderParams.acTransType = (char*)"B";</mark> 

- <mark>9 o3LOrderParams.acOrderType = (char*)"3L";</mark> 

<mark>10 o3LOrderParams.acProduct = (char*)"M";</mark> 

11 o3LOrderParams.acOrdDuration = (char*)"IOC"; 

Confidential [External] - Kambala Solutions Private Limited 

24 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

12 o3LOrderParams.acAccountId = InvuserID; 

<mark>13 o3LOrderParams.acUser = InvuserID;</mark> 

<mark>14 o3LOrderParams.acCustomerFirm = (char*)"C";</mark> 

<mark>15 o3LOrderParams.lQuantity = 100;</mark> 

<mark>16 o3LOrderParams.dPrice = 10000;</mark> 

<mark>17 o3LOrderParams.acOrdSrc = (char*)"CPPAPI";</mark> 

<mark>18 o3LMultiLegParams.acTrdSymbol_Leg2 = (char*)"ZEEL27FEB20F"; //Get from get Symbol call</mark> 

<mark>19 o3LMultiLegParams.acTransType_Leg2 = (char*)"S";</mark> 

<mark>20 o3LMultiLegParams.acTrdSymbol_Leg3=(char*)"ACC27FEB20F";</mark> 

<mark>21 //Get from get Symbol call 22 o3LMultiLegParams.acTransType_Leg3 = (char*)"S"; 23 o3LMultiLegParams.lQuantity_Leg2 = 50; 24 o3LMultiLegParams.dPrice_Leg2 = 10000; 25 o3LMultiLegParams.lQuantity_Leg3 = 50; 26 o3LMultiLegParams.dPrice_Leg3 = 10000; 27 pNorenControl->PlaceMultiLegOrder((char*)"pEchoBackData", 28 &o3LMultiLegParams, &o3LOrderParams,(char*)"JYOTHI"); 29</mark> 

<mark>30 tsCanOrderParams oCanOder; // To cancel Multi legged Order 31 memset(&oCanOder, 0, sizeof(tsCanOrderParams)); 32 oCanOder.acNorenOrdNum= (char*)"19111300000002"; //OrderNumber get generated after placing an order 33 oCanOder.acOrdSrc = (char*)"CPPAPI";</mark> 

34 pNorenControl->CancelOrder((char*)"pEchoBackData", &oCanOder, InvuserID); 

NOTE: No modify for multi leg orders. 

### **5.10 PLACE AFTER MARKET MULTI LEGGED ORDER** 

#### **[connects to Order Broker]** 

<u>tsOrderParams</u> required fields tsMultiLegParams required fields Function name : PlaceAfterMktMultiLegOrder(void * pEchoBackData, 

tsMultiLegParams * pMultiLegParams, tsOrderParams * pOrderParams, char * pInvUser ); 

Confidential [External] - Kambala Solutions Private Limited 

25 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

#### **Response Routine :** 

int AfterMktMultiLegOrderResponse(void * pEchoBackData, 

char * pNorenOrd, char * pGuiOrdId, char* pReqStatus, char* pRejReason, char* pExternalRemarks, char * pInvUser ); 

#### 5.10.1. **Code Snippet :** 

Sample 1: Order Duration should be "IOC" 

- 1 tsOrderParams o2LOrderParams; <mark>2 tsMultiLegParams o2LMultiLegParams; 3 o2LOrderParams.acTrdSymbol =(char*)"ZEEL30JAN20F"; //Get from get Symbol call</mark> 

- <mark>4 o2LOrderParams.acExchSeg = (char*)"NFO"; 5 o2LOrderParams.acTransType = (char*)"B"; 6 o2LOrderParams.acOrderType =(char*)"2L"; 7 o2LOrderParams.acProduct = (char*)"M"; 8 o2LOrderParams.acOrdDuration = (char*)"IOC"; 9 o2LOrderParams.acAccountId = InvuserID; 10 o2LOrderParams.acUser = InvuserID; 11 o2LOrderParams.acCustomerFirm = (char*)"C"; 12 o2LOrderParams.lQuantity = 10; 13 o2LOrderParams.dPrice = 12000; 14 o2LOrderParams.acOrdSrc = (char*)"CPPAPI"; 15 o2LOrderParams.acGuiOrdId =(char*)HWI902;// unique character must be assigned</mark> 

- <mark>16 o2LOrderParams.acExternalRemarks = (char*)"REM100"; 17 o2LMultiLegParams.acTrdSymbol_Leg2=(char*)"ZEEL27FEB20F";  //Get from get Symbol call</mark> 

- <mark>18 o2LMultiLegParams.acTransType_Leg2 = (char*)"B"; 19 o2LMultiLegParams.lQuantity_Leg2 = 50; 20 o2LMultiLegParams.dPrice_Leg2 =10000;</mark> 21 pNorenControl->PlaceAfterMktMultiLegOrder 

Confidential [External] - Kambala Solutions Private Limited 

26 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

22 ((char*)"pEchoBackData",&o2LMultiLegParams,&o2LOrderParams,InvuserID); 

### **5.11 EXIT COVER ORDER** 

#### **[connects to Order Broker]** 

Function Name : int ExitCoverOrder(void * pEchoBackData, 

char * acNorenOrdNum, char * pInvUser); // All function params are mandatory 

Response Routine : 

int ExitCoverOrderResp(void * pEchoBackData, 

char * pComments); 

#### _5.11.1._ **Code Snippet :** 

- 1 pNorenControl->ExitCoverOrder((char*)"pEchoBackData", 

- 2 23122900004007,InvuserID); 

### **5.12 EXIT BRACKET ORDER** 

#### **[connects to Order Broker]** 

**Function Name :** int ExitBracketOrder(void * pEchoBackData, 

char * acNorenOrdNum, char * pInvUser); // All function params mandatory 

#### **Response Routine :** 

int ExitBracketOrderResp(void * pEchoBackData, 

char * pComments); 

|Field|Value|
|---|---|
|pComments|SUCCESS|
||FAILURE|



#### 5.12.1. Code Snippet : 

- 1 pNorenControl->ExitBracketOrder((char*)"pEchoBackData", 

- 2 23122900003997,InvuserID); 

Confidential [External] - Kambala Solutions Private Limited 

27 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

### **5.13 ORDER HISTORY** 

#### **[connects to Request Broker]** 

Will return all the Orders placed by that user on that day. 

**Function name:** OrderHistory(void * pEchoBackData, 

char * pNorenOrderNo, char * pIgnore ); //pIgnore = nullptr 

#### **Response routine:** 

int OrderHistoryStart(void * pEchoBackData); 

int OrderHistory(void * pEchoBackData, 

tsOrderHistory * pOrderHistory); 

int OrderHistoryEnd(void * pEchoBackData); 

#### 5.13.1. **Code Snippet :** 

- 1 pNorenControl->OrderHistory((char*)"pEchoBackData", 

- 2 (char*)"24020200000242", (char*)"JYOTHI"); 

### **5.14 GET ORDER** 

#### **[connects to Request Broker]** 

This will return all the orders placed for that user on that day. 

Function name:  int GetOrders(void * pEchoBackData, 

char * pInvUser); // All function params are mandatory 

#### **Response Routine:** 

int GetOrdersStart(void * pEchoBackData); 

int GetOrders(void * pEchoBackData, 

tsOrderHistory * pGetOrders); 

int GetOrdersEnd(void * pEchoBackData); 

#### 5.14.1. **Code Snippet :** 

- 1 pNorenControl->GetOrders((char*)"pEchoBackData",InvUserID); 

### **5.15 GET ORDER FOR ACCOUNT** 

Confidential [External] - Kambala Solutions Private Limited 

28 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

#### **[connects to Request Broker]** 

This will return all the orders placed for that account on that day. 

**Function name:** int GetOrdersAcct(void * pEchoBackData, 

char * pAccount); // All function params are mandatory 

#### **Response Routine:** 

int GetOrdersStart(void * pEchoBackData); int GetOrders(void * pEchoBackData, tsOrderHistory * pGetOrders); 

int GetOrdersEnd(void * pEchoBackData); 

#### 5.15.1. **Code Snippet :** 

1 pNorenControl->GetOrdersAcct((char*)"pEchoBackData",  (char*)"JYOTHI"); 

### **5.16 GET ALL ORDER** 

#### **[connects to Request Broker]** 

This will return all the order details from the given time. If both lUpdateTimeSec and lUpdateTimeNsec  are set to 0, the function returns all the order details for the day. These values are provided by CAPI  tsOrderUpdate.lNorenUpdateTimeEpoch & tsOrderUpdate.lNorenUpdateTimeNanoSec with respect to lUpdateTimeSec and lUpdateTimeNsec. 

**Function name:** int GetAllOrders(void *pEchoBackData, 

long lUpdateTimeSec, long lUpdateTimeNsec=0); // All function params are mandatory 

#### **Response Routine:** 

int GetAllOrdersStart(void * pEchoBackData); int GetAllOrders(void * pEchoBackData, tsOrderHistory * pGetOrders); 

int GetAllOrdersEnd(void * pEchoBackData); 

#### 5.16.1. **Code Snippet :** 

Confidential [External] - Kambala Solutions Private Limited 

29 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

- 1 pNorenControl->GetAllOrders((char*)"pEchoBackData",1715752349,371503014); 

Here is an example illustrating the process: 

To retrieve all orders that were updated after the specified time (give both seconds and nanoseconds), you can refer to the lNorenUpdateTimeEpoch and lNorenUpdateTimeNanoSec in the order updates. 

Place buy order for XYZ 100 shares at price 55 and Place Sell order for XYZ 100 shares at price 50 each. 

while expecting the order updates for all these order , If the disconnections occurs and we received last order update with  NOREN_TIME_STAMP as 1717561754 and NOREN_NSECS  as 468583321 

To Retrieve the Orders, Updated After a Specific Time with  lUpdateTimeSec 1717561754 seconds and lUpdateTimeNsec 468583321 nanoseconds (both in epoch format). 

You will check lNorenUpdateTimeEpoch and lNorenUpdateTimeNanoSec fields in order updates when we call GetAllOrders API. 

If both lUpdateTimeSec and lUpdateTimeNsec  are set to 0, the function returns all the order details for the day. 

### **5.17 TRADE HISTORY** 

#### **[connects to Request Broker]** 

This will return all the fill details of that user on that day. 

**Function name:** int TradeHistory(void * pEchoBackData, 

char * pInvUser); // All function params are mandatory 

#### **Response Routine :** 

int TradeHistoryStart(void* pEchoBackData); 

int TradeHistory(void* pEchoBackData, 

tsFillReport* pFillReport); 

int TradeHistoryEnd(void* pEchoBackData); 

#### 5.17.1. **Code Snippet :** 

1 pNorenControl->TradeHistory((char*)"pEchoBackData", (char*)"JYOTHI"); 

Confidential [External] - Kambala Solutions Private Limited 

30 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

### **5.18 TRADE HISTORY FOR ACCOUNT** 

#### **[connects to Request Broker]** 

This will return all the fill details of that account on that day. 

Function name: int TradeHistoryAcct(void * pEchoBackData, 

char * pInvAccount); // All function params are mandatory 

#### **Response Routine :** 

int TradeHistoryStart(void* pEchoBackData); int TradeHistory(void* pEchoBackData, tsFillReport* pFillReport); 

int TradeHistoryEnd(void* pEchoBackData); 

#### 5.18.1. **Code Snippet :** 

1 pNorenControl->TradeHistoryAcct((char*)"pEchoBackData", (char*)"JYOTHI"); 

### **5.19 ALL TRADE HISTORY** 

#### **[connects to Request Broker]** 

This will return all the trade details from the given time. If both lUpdateTimeSec and lUpdateTimeNsec  are set to 0, the function returns all the trade details for the day. These values are provided by CAPI  tsFillReport.lNorenUpdateTimeEpoch & tsFillReport.lNorenUpdateTimeNanoSec with respect to lUpdateTimeSec and lUpdateTimeNsec. 

**Function name:** int AllTradeHistory(void *pEchoBackData, 

long lUpdateTimeSec, long lUpdateTimeNsec=0); // All function params are mandatory 

#### **Response Routine :** 

int AllTradeHistoryStart(void* pEchoBackData); 

int AllTradeHistory(void* pEchoBackData, tsFillReport* pFillReport); 

int AllTradeHistoryEnd(void* pEchoBackData); 

#### 5.19.1. **Code Snippet :** 

Confidential [External] - Kambala Solutions Private Limited 

31 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

- 1 pNorenControl->AllTradeHistory((char*)"pEchoBackData", 1715752349,371503014); 

Here is an example illustrating the process: 

To retrieve all traded orders that were updated after the specified time (give both seconds and nanoseconds), you can refer to the lNorenUpdateTimeEpoch and lNorenUpdateTimeNanoSec in the order updates. 

Place buy order for XYZ 100 shares at price 55 and Place Sell order for XYZ 100 shares at price 50 each. 

when the order gets traded, we will receive the NOREN_TIME_STAMP and NOREN_NSECS in order updates. 

while expecting the order updates for all these order , If the disconnection occurs and we received last traded order update with <mark>NOREN_TIME_STAMP as 1717561796 and NOREN_NSECS as 45557658</mark> 

To Retrieve the Orders, Updated After a Specific Time using AllTradeHistory API call 

with <mark>lUpdateTimeSec 1717561796 seconds and lUpdateTimeNsec 45557658</mark> nanoseconds (both in epoch format). 

You will check <mark>lNorenUpdateTimeEpoch and lNorenUpdateTimeNanoSec</mark> fields in order updates when we call AllTradeHistory API. 

If both lUpdateTimeSec and lUpdateTimeNsec are set to 0, the function returns all the trade details for the day. 

### **5.20 TRADE ENHANCEMENT SUBSCRIBE** 

#### **[connects to Order Broker]** 

This API facilitates the give-up process for traded orders, here the trade statuses (acFillStatus) received include Fill Cancel, Fill Modify and Fill giveup. 

#### **Function:** 

int TradeEnhancementSubscribe(void *pEchoBackData); 

#### **Response Routine:** 

int TradeEnhancementReport(tsTradeReport *pTradeReport, 

void *pEchoBackData); 

|**Order Status**|**Representation1**|**Representation2**|
|---|---|---|
|Fill Cancelled|4|Fill Cancelled|



Confidential [External] - Kambala Solutions Private Limited 

32 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|Fill Modify|m|Fill Modify|
|---|---|---|
|Fill giveup|g|Fill giveup|



### **5.21 TRADE ENHANCEMENT UNSUBSCRIBE** 

#### **[connects to Order Broker]** 

#### **Function:** 

int TradeEnhancementUnSubscribe(void *pEchoBackData); 

#### **Response Routine:** 

int TradeEnhancementUnSubscribeResponse(void *pEchoBackData, 

char *pStatus); 

|**Field**|**Value**|**Description**|
|---|---|---|
|pStatus|OK|SUCCESS|
||NOT_OK|FAILURE|



### **5.22 GET AMO STATUS** 

#### **[connects to Order Broker]** 

#### **Function:** 

int GetAmoStatus(void * pEchoBackData, 

char * pExchSeg); 

#### **Response Routine:** 

int AmoStatusStart(void * pEchoBackData); 

int AmoStatusResponse(void * pEchoBackData, 

char * pExchSeg, 

char * pAmoStatus); // All function params are mandatory int AmoStatusEnd(void * pEchoBackData); 

|**AMO Status**|**Description**|
|---|---|
|PUSH|Any orders placed as AMO will be directly validated and sent to exchange<br>connectors|
|HOLD|AMO will be stored|
|STOP|AMO will be rejected|



Confidential [External] - Kambala Solutions Private Limited 

33 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

#### 5.22.1. **Code Snippet :** 

1 pNorenControl->GetAmoStatus((char*)"pEchoBackData", (char*)"NSE"); 

### **5.23 GET EXTERNAL REMARKS** 

#### **[connects to Request Broker]** 

#### **Function:** 

int GetExternalRemarks(void *pEchoBackData, 

char *pNorenOrderNo); // All function params are mandatory 

#### **Response Routine:** 

int GetExternalRemarksStart(void *pEchoBackData); 

int GetExternalRemarksResponse(void *pEchoBackData, 

char *pNorenOrderNo, char *pExternalRemarks); 

int GetExternalRemarksEnd(void *pEchoBackData); 

#### 5.23.1. **Code Snippet :** 

1 pNorenControl->GetExternalRemarks((char*)"GetExtrRmks", 25021900001053); 

### **5.24 GET ORDER NUMBER** 

#### **[connects to Request Broker]** 

#### **Function:** 

int GetOrderNumber(void *pEchoBackData, 

char *pExternalRemarks); // All function params are mandatory 

#### **Response Routine:** 

int GetOrderNumberStart(void *pEchoBackData); 

int GetOrderNumberResponse(void *pEchoBackData, 

char *pExternalRemarks char *pNorenOrderNo); 

int GetOrderNumberEnd(void *pEchoBackData); 

#### 5.24.1. **Code Snippet :** 

Confidential [External] - Kambala Solutions Private Limited 

34 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

- 1 pNorenControl->GetOrderNumber((char*)"GetExtrRmks", (char*)"ABC123"); 

NOTE: This API is only useful if you are using unique External Remarks. 

### **5.25 GET ORDER NUMBER BY GUI** 

#### **[connects to Request Broker]** 

This API is used to retrieve the NorenOrderNumber along with its ReportType by passing the corresponding GuiOrdId in the request. 

#### **Function:** 

int GetOrderNumberByGui(void *pEchoBackData, 

char *pGuiOrdId); 

#### **Response Routine:** 

int GetOrderNumberByGuiStart(void *pEchoBackData); 

int GetOrderNumberByGuiResponse(void *pEchoBackData, 

char *pGuiOrdId, char *pNorenOrderNo, char *pReportType); 

int GetOrderNumberByGuiEnd(void *pEchoBackData); 

#### 5.25.1. **Code Snippet :** 

- 1 pNorenControl->GetOrderNumberByGui((char*)"pEchoBackData", (char*)"ABC123"); 

### **5.26 REGENERATE COVER ORDER** 

#### **[connects to Order Broker]** 

#### **Function Name :** 

int RegenerateCoverOrder(void *pEchoBackData, 

char *acNorenOrdNum, 

char *pInvUser); // All function params are mandatory 

#### **Response Routine :** 

int RegenerateCoverOrderResp(void *pEchoBackData, 

char *pComments); 

Confidential [External] - Kambala Solutions Private Limited 

35 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|**Field**|**Value**|
|---|---|
|pComments|SUCCESS|



#### 5.26.1. **Code Snippet :** 

- 1 pNorenControl->RegenerateCoverOrder((char*)"pEchoBackData", 23122900003997,(char*)"JYOTHI"); 

<mark>Note: For the RegenerateCoverOrder api call, pComments will always indicate success, therefore, you should ensure to include valid NorenOrdNum in the request.</mark> 

### **5.27 REGENERATE BRACKET ORDER** 

#### **[connects to Order Broker]** 

**Function Name :** 

int RegenerateBracketOrder(void *pEchoBackData, 

char *acNorenOrdNum, 

char *pInvUser); // All function params are mandatory 

#### **Response Routine :** 

int RegenerateBracketOrderResp(void *pEchoBackData, 

char *pComments); 

|**Field**|**Value**|
|---|---|
|pComments|SUCCESS|



#### 5.27.1. **Code Snippet :** 

- 1 pNorenControl->RegenerateBracketOrder( 

- 2 (char*)"pEchoBackData",23122900003998 ,(char*)"JYOTHI"); 

<mark>Note: For the RegenerateBracketOrder api call, pComments will always indicate success, therefore, you should ensure to include valid NorenOrdNum in the request.</mark> 

### **5.28 GET POSITIONS** 

#### **[connects to Request Broker]** 

This will give the list of Positions mapped to the Logged in User for that day. Required function params 

**Function name** : int GetPositions(char * pInvAccount, 

Confidential [External] - Kambala Solutions Private Limited 

36 of  94 

#### **Orders,Positions, and Holdings API  v2.20.2** 

char * pExchSeg, char * pSymbol, char * pProduct, void * pEchoBackData, char * pIgnore); <mark>//pIgnore = nullptr</mark> 

#### **Response Routine :** 

int GetPositionsStart(void* pEchoBackData); 

int GetPositions(tsPosData** pPositionUpdate, 

int   PositionUpdateSize, 

void* pEchoBackData); 

int GetPositionsEnd(void* pEchoBackData); 

#### 5.28.1. **Code Snippet :** 

Sample 1: 

- 1 pNorenControl->GetPositions((char*)"SAM1", nullptr, <mark>nullptr/*token*/,nullptr,(char*)"pEchoBackData",</mark> 

- 2 (char*)"SHRAMITH"); 

Sample 2: 

- 1 pNorenControl->GetPositions((char*)"SAM1",(char*)"NSE", 

- <mark>2 (char*)"22",(char*)"M",(char*)"pEchoBackData",</mark> 

- <mark>3 (char*)"SHRAMITH"); //PositionUpdates are received once the</mark> order gets traded 

#### Note: PositionUpdates are only called when Order gets traded. 

#### 5.28.2. **Formula For Displaying Amount in UI** 

To calculate the Amount for UI display in Rupees, use the following formula: 

#### 1. **DayBuyAmount (UI) = (DayBuyAmount from API / (pow 10^ PricePrecision)) x PriceMultiplier** 

Here, PricePrecision and PriceMultiplier are obtained from tsSymbolData, tsSecurityInfo, and tsGetBrokerageParams, which can be retrieved using either GetAllSymbols, SecurityInfo, and GetBrokerage APIs. 

Confidential [External] - Kambala Solutions Private Limited 

37 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

#### 2. **DayBuyAvgPrice (UI) = ((DayBuyAmount from API / (pow 10^ PricePrecision))/ Multiplier) /DayBuyQty** 

Above formula is used to calculate DayBuyAvgPrice for UI display. 

The fields from CAPI structures are mapped as follows: 

- **lPricePrecision** corresponds to **PricePrecision** 

- **lMultiplier** corresponds to **Multiplier** 

- **dPriceMultiplier** corresponds to **PriceMultiplier** 

These are the fields provided for your reference. 

**<mark>Note : Only Applicable for Position API.</mark>** 

### **5.29 GET ALL POSITIONS** 

**[connects to Request Broker]** 

Returns the positions updated greater equal to provided timestamp [Time stamp 

resolution might vary on future release]. If Timestamp is set to 0, the function returns all 

the positions. This value is provided by CAPI **tsPosData.lUpdateTime** . **Function name:** int GetAllPositions(void *pEchoBackData, 

long lResolutionTime) // All function params are mandatory 

#### **Response Routine :** 

int GetAllPositionsStart(void* pEchoBackData); 

int GetAllPositions(tsPosData** pPositionUpdate, 

int   PositionUpdateSize, 

void* pEchoBackData); 

int GetAllPositionsEnd(void* pEchoBackData); 

Note: 

1) dOpenSellQty/ dOpenSellAmount 

dOpenBuyQty/dOpenBuyAmount 

The open qty field will have the value post position update after one trade get executed for the combination of client, exch-seg, scrip & product. 

2) The **tsPosData.lUpdateTime** field in the Position API indicates the resolution time, captured as a unique value at the microsecond level. This timestamp is guaranteed to be sequential across all position updates. 

Confidential [External] - Kambala Solutions Private Limited 

38 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

#### 5.29.1. **Code Snippet :** 

1 pNorenControl->GetAllPositions((char*)"pEchoBackData", 0); 

### **5.30 PARTIAL POSITION CONVERSION** 

#### **[connects to Order Broker]** 

**Function name :** int PartialPosConv(void * pEchoBackData, 

tsPartialPosConvParams *  pPartialPosConvParams, //All fields mandatory char * pIgnore ); //pIgnore = nullptr 

|**Field**|**Description**|
|---|---|
|pPartialPosConvParams->iMsgFlag|1 -> Buy and Day<br>2 -> Buy and CF<br>3 -> Sell and Day<br>4 -> Sell and CF|



#### **Response Routine :** 

#### int PartialPosConResponse(void * pEchoBackData, 

char * pText); 

|**Field**|**Values**|**Description**|
|---|---|---|
|pText|OK|SUCCESS|
||Error message||



#### 5.30.1. **Code Snippet :** 

- 1 tsPartialPosConvParams oPosConvParams; 

- <mark>2 memset(&oPosConvParams, 0, sizeof(tsPartialPosConvParams));</mark> 

- <mark>3 oPosConvParams.acAccountId = InvuserID;</mark> 

- <mark>" - "</mark> 

- <mark>4 oPosConvParams.acTrdSymbol = (char*)</mark> <u><mark>ACC EQ</mark></u> <mark>; //Get from get Symbol call</mark> 

- 5 oPosConvParams.acExchSeg = (char*)"NSE"; 

Confidential [External] - Kambala Solutions Private Limited 

39 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

- 6 oPosConvParams.acOldProduct = (char*)"I"; 

- <mark>7 oPosConvParams.acNewProduct = (char*)"C";</mark> 

- <mark>8 oPosConvParams.lQuanToFill = 10;</mark> 

- <mark>9 oPosConvParams.iMsgFlag = 1;// 1 -> Buy and Day,2->Buy and CF,3->Sell and Day,4->Sell and CF</mark> 

<mark>10 oPosConvParams.acOrderSrc = (char*)"CPPAPI";</mark> 

<mark>11 oPosConvParams.acSrcUserId = userID;</mark> 

<mark>12 pNorenControl->PartialPosConv((char*)"pEchoBackData",</mark> 

13 &oPosConvParams,nullptr); 

### **5.31 GET POSITION CONVERSION** 

#### **[connects to Request Broker]** 

Retrieves details of position conversions for all user. 

#### **Function:** 

int GetPositionConv(void *pEchoBackData, 

char * pIgnore); //pIgnore = nullptr 

#### **Response Routine:** 

int GetPositionConvStart(void * pEchoBackData) 

int GetPositionConvResponse(void *pEchoBackData, 

tsPosConvParams *pPosConvParams) 

int GetPositionConvEnd(void * pEchoBackData) 

#### 5.31.1. **Code Snippet :** 

- 1 pNorenControl->GetPositionConv((char*)"pEchoBackData", 

- 2 nullptr); 

### **5.32 POSITION ADMIN SUBSCRIBE** 

#### **[connects to Order Broker]** 

Sends a subscription to Noren system (OMS) to subscribe for the POSITION updates. In response execution reports will give Position Update. 

#### **Function name:** 

int PositionAdminSubscribe(void* pEchoBackData); 

#### **Response Routine:** 

Confidential [External] - Kambala Solutions Private Limited 

40 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

int PositionUpdate(tsPosData** pPositionUpdate, 

int   PositionUpdateSize, 

void* pEchoBackData); 

### **5.33 POSITION ADMIN UNSUBSCRIBE** 

#### **[connects to Order Broker]** 

Removes the subscription of POSITION updates from the Noren system (OMS). **Function name:** 

int PositionAdminUnSubscribe(void* pEchoBackData); 

#### **Response Routine:** 

int PositionAdminUnSubscribeResponse(void * pEchoBackData, 

char * pStatus); //  pStatus Description 

### **5.34 VIEW HOLDINGS** 

#### **[connects to Request Broker]** 

**Function Name:** ViewHoldings(void * pEchoBackData, 

char * pInvAccountId, char * pProduct, char * pInvUser); // All function params are mandatory 

#### **Response Routine:** 

int ViewHoldingsStart(void * pEchoBackData, 

char * pInvAccountId); 

int ViewHoldings(void * pEchoBackData, 

<u>tsViewHoldings</u> * pViewHoldings); 

int ViewHoldingsEnd(void * pEchoBackData, 

char * pInvAccountId); 

#### 5.34.1. **Code Snippet :** 

1 pNorenControl->ViewHoldings((char*)"pEchoBackData", (char*)"JYOTHI", (char*)"C", (char*)"JYOTHI"); 

### **5.35 ADD HOLDINGS** 

#### **[connects to Request Broker]** 

Confidential [External] - Kambala Solutions Private Limited 

41 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

<u>tsAddHoldings required felds</u> 

**<mark>Used for Pledge & EDIS updates only, avoid this api call for bulk holding update in BOD</mark> Function:** int AddHoldings(void * pEchoBackData, 

tsAddHoldings * pAddHoldingParams); 

#### **Response Routine:** 

int AddHoldingsResponse(char * pStatus, 

void * pEchoBackData); 

|**Field**|**Value**|**Description**|
|---|---|---|
|pStatus|OK|SUCCESS|
||NOT_OK|FAILURE|



#### 5.35.1. **Code Snippet :** 

- 1 tsAddHoldings oAddHold; 

- <mark>2 oAddHold.acAccountId = InvuserID;</mark> 

<mark>3 oAddHold.acProduct = (char*)"C"; 4 oAddHold.iExchSegSize = 1; 5 oAddHold.ppExchSeg = new char*[oAddHold.iExchSegSize]; 6 oAddHold.ppExchSeg[0] = (char*)"NSE"; 7 oAddHold.iTokenSize = 1; 8 oAddHold.ppToken = new char*[oAddHold.iTokenSize]; 9 oAddHold.ppToken[0] = 11868; 10 oAddHold.acUserId = InvuserID; 11 oAddHold.acBrokerId = (char*)"KSPL"; 12 oAddHold.dQuantity = 10; 13 oAddHold.dCollateralQty = 50 ; 14 oAddHold.dBrokerCollateralQty = 5; 15 oAddHold.dDpHoldQty = 2; 16 oAddHold.dBenfHoldQty = 3; 17 oAddHold.dUnplgdHoldQty = 5; 18 oAddHold.iCollateralMode = 0; 19 oAddHold.dHairCut = 0.6;</mark> 20 oAddHold.dClosePrice = 10000; 

Confidential [External] - Kambala Solutions Private Limited 

42 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

21 oAddHold.dBrokerHairCut = 0.5; <mark>22 oAddHold.dUploadPrice = 10050; 23 oAddHold.bIsCollateral =(char*)"true"; 24 oAddHold.acInterOPKey = (char*)"63MOONS"; 25 oAddHold.acInterOPExchSeg = (char*)"EQT"; 26 pNorenControl->AddHoldings((char*)"pEchoBackData",</mark> &oAddHold); 

**<mark>Note : AddHoldings is absoulte value, where it refers to setting the holdings to a specifc amount</mark>** 

### **5.36 ADD T1 HOLDINGS** 

#### **[connects to Request Broker]** 

<u>tsAddHoldings required felds</u> 

#### **<mark>Used for Pledge & EDIS updates only, avoid this api call for bulk holding update in BOD</mark>** 

**Function:** int AddT1Holdings(void * pEchoBackData, 

tsAddHoldings * pAddHoldingParams); 

#### **Response Routine:** 

int AddT1HoldingsResponse(char * pStatus, 

void * pEchoBackData); 

#### 5.36.1. **Code Snippet :** 

- 1 tsAddHoldings oAddHold; 

- <mark>2 oAddHold.acAccountId = InvuserID;</mark> 

- <mark>3 oAddHold.acProduct = (char*)"C";</mark> 

- <mark>4 oAddHold.iExchSegSize = 1;</mark> 

- <mark>5 oAddHold.ppExchSeg = new char*[oAddHold.iExchSegSize];</mark> 

- <mark>6 oAddHold.ppExchSeg[0] = (char*)"NSE";</mark> 

- <mark>7 oAddHold.iTokenSize = 1;</mark> 

- <mark>8 oAddHold.ppToken = new char*[oAddHold.iTokenSize];</mark> 

- <mark>9 oAddHold.ppToken[0] = 11868;</mark> 

<mark>10 oAddHold.acUserId = InvuserID;</mark> 

<mark>11 oAddHold.acBrokerId = KSPL;</mark> 

12 oAddHold.dQuantity = 5; 

Confidential [External] - Kambala Solutions Private Limited 

43 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

13 oAddHold.acInterOPKey = (char*)"63MOONS"; 

<mark>14 oAddHold.acInterOPExchSeg = (char*)"EQT";</mark> 

<mark>15 pNorenControl->AddT1Holdings((char*)"pEchoBackData",</mark> &oAddHold); 

### **5.37 MODIFY HOLDINGS** 

#### **[connects to Request Broker]** 

<u>tsModHoldings required felds</u> 

#### **<mark>Used for Pledge & EDIS updates only, avoid this api call for bulk holding update in BOD</mark>** 

**Function:** int ModifyHoldings(void * pEchoBackData, 

tsModHoldings * pModHoldingParams); // All function params are mandatory 

#### **Response Routine:** 

int ModifyHoldingsResponse(char * pStatus, 

char * pRejReason, void * pEchoBackData); 

|**Field**|**Value**|**Description**|
|---|---|---|
|pStatus|OK|SUCCESS|
||NOT_OK|FAILURE|
|pRejReason||Rejection Reason|



#### 5.37.1. **Code Snippet :** 

- 1 tsModHoldings oModHold; 

- <mark>2 oModHold.acAccountId = InvuserID;</mark> 

- <mark>3 oModHold.acProduct = (char*)"C";</mark> 

- <mark>4 oModHold.iExchSegSize = 1;</mark> 

- <mark>5 oModHold.ppExchSeg= new char*[oModHold.iExchSegSize];</mark> 

- <mark>6 oModHold.ppExchSeg[0] = (char*)"NSE";</mark> 

- 7 oModHold.iTokenSize = 1; 

Confidential [External] - Kambala Solutions Private Limited 

44 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

- 8 oModHold.ppToken = new char*[oModHold.iTokenSize]; 

- <mark>9 oModHold.ppToken[0] = 11868;</mark> 

- <mark>10 oModHold.acUserId = InvuserID;</mark> 

- <mark>11 oModHold.acBrokerId = (char*)"KSPL";</mark> 

- <mark>12 oModHold.dQuantity = 100;</mark> 

- <mark>13 oModHold.dCollateralQty = 50;</mark> 

- <mark>14 oModHold.dBrokerCollateralQty = 5;</mark> 

<mark>15 oModHold.dDpHoldQty = 10;</mark> 

- <mark>16 oModHold.dBenfHoldQty = 3;</mark> 

- <mark>17 oModHold.dUnplgdHoldQty = 4;</mark> 

<mark>18 oModHold.acInterOPKey = (char*)"63MOONS";</mark> 

- <mark>19 oModHold.acInterOPExchSeg = (char*)"EQT";</mark> 

- <mark>20 pNorenControl->ModifyHoldings((char*)"pEchoBackData",</mark> &oModHold); 

#### **<mark>Note:</mark>** 

- **<mark>ModifyHoldings is relative value, which refers to adjusting the holdings by adding or subtracting from the current amount.</mark>** 

- At  a time, **only one** of the following quantities can be modified using the **<u>tsModHoldings</u>** structure: 

   - Holding Quantity 

         - **dQuantity in tsModHoldings** 

   - Holding Quantity & Collateral Quantity 

      - **dQuantity and dCollateralQty fields in tsModHoldings** 

   - Broker Collateral 

#### - **dBrokerCollateralQty in tsModHoldings** 

- DP Holding Quantity 

#### - **dDpHoldQty in tsModHoldings** 

   - Beneficiary holding quantity 

         - **dBenfHoldQty in tsModHoldings** 

   - Unpledged holding quantity 

      - **dUnplgdHoldQty  in tsModHoldings** 

- If acInterOPKey and acInterOPExchSeg are available in the scrip details, they are mandatory and must be sent; otherwise, do not send these fields. 

Confidential [External] - Kambala Solutions Private Limited 

45 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

### **5.38 SUBSCRIBE POSITION CONVERSION** 

#### **[connects to Order Broker]** 

**Function:** int PosConvSubscribe(void * pEchoBackData); 

#### **Response Routine:** 

int PosConvUpdate(tsPosConvParams * pPosConvParams, 

void * pEchoBackData); 

### **5.39 UNSUBSCRIBE POSITION CONVERSION** 

#### **[connects to Order Broker]** 

**Function:** int PosConvUnSubscribe(void * pEchoBackData); 

#### **Response Routine:** 

int PosConvUnSubscribeResponse(char * pStatus, 

void * pEchoBackData); //  pStatus Description 

### **5.40 PUBLISH ABS ISIN HOLDINGS** 

#### **[connects to Request Broker]** 

API to update and publish absolute ISIN holdings, including updated EPI quantities. tsAbsIsinHoldings required fields 

**Function:** int PublishAbsIsinHoldings(void * pEchoBackData, 

tsAbsIsinHoldings *pAbsIsinHoldParams); 

#### **Response Routine:** 

int AbsIsinHoldingsResponse(char * pStatus, 

void * pEchoBackData); 

|**Field**|**Value**|**Description**|
|---|---|---|
|pStatus|OK|SUCCESS|
||NOT_OK|FAILURE|



#### 5.40.1. **Code Snippet :** 

Confidential [External] - Kambala Solutions Private Limited 

46 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

- 1 tsAbsIsinHoldings oAbsIsinHold; 

- <mark>2 oAbsIsinHold.acProduct = (char*)"C";</mark> 

- <mark>3 oAbsIsinHold.acBrokerId = (char*)"KSPL";</mark> 

- <mark>4 oAbsIsinHold.dQuantity = 10;</mark> 

- <mark>5 oAbsIsinHold.dCollateralQty = 15;</mark> 

- <mark>6 oAbsIsinHold.dBrokerCollateralQty = 11;</mark> 

- <mark>7 oAbsIsinHold.dDpHoldQty = 12;</mark> 

- <mark>8 oAbsIsinHold.dBenfHoldQty = 13;</mark> 

- <mark>9 oAbsIsinHold.dUnplgdHoldQty = 14;</mark> 

<mark>10 oAbsIsinHold.iCollateralMode = 1;</mark> 

<mark>11 oAbsIsinHold.dHairCut = 0.5;</mark> 

<mark>12 oAbsIsinHold.dClosePrice = 200;</mark> 

<mark>13 oAbsIsinHold.dBrokerHairCut = 0.1;</mark> 

<mark>14 oAbsIsinHold.dUploadPrice = 188;</mark> 

<mark>15 oAbsIsinHold.dEqtBrokerCollateralQty = 16;</mark> 

<mark>16 oAbsIsinHold.dDerBrokerCollateralQty = 17;</mark> 

<mark>17 oAbsIsinHold.dFxBrokerCollateralQty = 18;</mark> 

<mark>18 oAbsIsinHold.dComBrokerCollateralQty = 19;</mark> 

<mark>19 oAbsIsinHold.dEpiQty = 21;</mark> 

<mark>20 oAbsIsinHold.acIsin = (char*)"INE012A01025";</mark> 

<mark>21 oAbsIsinHold.acAccountId = (char*)"JYOTHI";</mark> 

<mark>22 oAbsIsinHold.acUserId = (char*)"JYOTHI";</mark> 

<mark>23 pNorenControl->PublishAbsIsinHoldings(ClientData,</mark> 

24 &oAbsIsinHold); 

|**Field**|**Value**|**Description**|
|---|---|---|
|pStatus|OK|SUCCESS|
||NOT_OK|FAILURE|



Note : When you subscribe to the HoldingsUpdateSubscribe API call, a HoldingsUpdate will be generated 

Confidential [External] - Kambala Solutions Private Limited 

47 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

### **5.41 HOLDINGS UPDATE SUBSCRIBE** 

#### **[connects to Request Broker]** 

**Function:** int HoldingsUpdateSubscribe(void * pEchoBackData); 

#### **Response Routine:** 

int HoldingsUpdate(tsViewHoldings * pViewHoldings, 

void * pEchoBackData); 

### **5.42 HOLDINGS UPDATE UNSUBSCRIBE** 

#### **[connects to Request Broker]** 

**Function:** int HoldingsUpdateUnSubscribe(void * pEchoBackData); 

#### **Response Routine:** 

int HoldingsUpdateUnSubscribeResponse(char * pStatus, 

void * pEchoBackData); //  pStatus Description 

### **5.43 GET VERSION** 

#### **Function:** 

GetApiVersion(char *& pVersion); 

pVersion variable will be returned with the API version. 

### **5.44 GET ERROR DESCRIPTION** 

#### **Function:** 

char * GetErrorDescription(ErrorCode e); This function can be used to get the error descriptions. 

### **5.45 CALL BACK ERROR** 

#### **Response Routine :** 

int CallBackError(void *pEchoBackData, 

#### <u>tsCallbackErrorParams</u> *pCallbackErrorParams); 

CallBackError is triggered in response to pull-based API requests to report errors using 

an ErrorCode. 

Note: 

1) For Multi response requests (e.g., start response, multiple responses, and end response), the echoback data should be freed only after receiving the end response. 

Confidential [External] - Kambala Solutions Private Limited 

48 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

2) For single-response request (e.g., one request followed by a single response), the echoback data should be freed only after receiving the either response or callback error is returned from CAPI. 

### **5.46 SET LOG WRITING** 

API to configure logging behavior using logs and timestamp 

#### **Function Name :** 

int SetLogWriting(bool bLogs, 

bool bTimestamp); 

#### **Parameter:** 

- bLogs 

   - Enables or disables log generation 

   - default values is false 

   - when set to true, detailed logs of API request and response will be generated. 

- bTimestamp 

   - Enables or disables timestamp logging 

   - default values is false 

   - when set to true, timestamps will be added at each stage of processing. 

#### 5.46.1. **Log writing Format:** 

#### **<HH:MM:SS> <nanoseconds> [Field1] <Field2> <Field3> <Field4>** 

#### **<EchoBackData_address>** 

#### **Field Definitions :** 

- Field1 - Log Type 

   - A : API Call 

   - R : API Response 

   - P : Subscription Data 

- Field2 - API Request and its corresponding API call name. 

- Field3 - Processing Stage 

   - AR : API request start 

   - ST : Start 

   - RQ : Request 

   - CB : Callback 

   - RS : Response 

Confidential [External] - Kambala Solutions Private Limited 

49 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

   - EN : End 

- Field4 - Log Timing Position 

   - B : Before 

   - S : Start 

   - A : After 

### **5.47 SHUTDOWN CONTROL** 

This function is called to securely close all the established connections and release utilized heap memory by noren process. Before shutting down CNorenClientCleanUp function will allow the client’s use their cleaning up logic. 

#### **Function Name :** 

int shutdown_Control(); 

#### **Response Routine :** 

int CNorenClientCleanUp(CNorenControl* pCNorenControl); 

Confidential [External] - Kambala Solutions Private Limited 

50 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

## **6 BROKER CONNECTION STATUS** 

### **6.1 ORDER CHANNEL BROKER** 

#### **Connection callback:** 

virtual int CNorenClientOConnected(CNorenControl* pCNorenControl) = 0; 

#### **Re-Connection callback:** 

virtual int CNorenClientOReConnected(CNorenControl* pCNorenControl) = 0; 

#### **Dis-Connection callback:** 

virtual int CNorenClientODisConnected(CNorenControl* pCNorenControl) = 0; 

### **6.2 REQUEST CHANNEL BROKER** 

#### **Connection callback:** 

virtual int CNorenClientRConnected(CNorenControl* pCNorenControl) = 0; **Re-Connection callback:** 

virtual int CNorenClientRReConnected(CNorenControl* pCNorenControl) = 0; **Dis-Connection callback:** 

virtual int CNorenClientRDisConnected(CNorenControl* pCNorenControl) = 0; 

### **6.3 FEED CHANNEL BROKER** 

#### **Connection callback:** 

virtual int CNorenClientFConnected(CNorenControl* pCNorenControl) = 0; 

#### **Re-Connection callback:** 

virtual int CNorenClientFReConnected(CNorenControl* pCNorenControl) = 0; **Dis-Connection callback:** 

virtual int CNorenClientFDisConnected(CNorenControl* pCNorenControl) = 0; 

Confidential [External] - Kambala Solutions Private Limited 

51 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

## **7 ANNEXURE** 

### **7.1 PLACE ORDER** 

|**ERROR MESSAGE**|**DESCRIPTION**|
|---|---|
|“ORA:User signed off -<user>”|Trying to place order without signing In.|
|"ORA:Scrip data not found in scrip master-<scrip>”|Placing a scrip which is not there in scrip master.|
|"ORA:user data not found !!-<user>"|Trying to place an order for user ID which is not<br>registered.|
|“ORA:Client data not found-<clientid>”|Trying to place an order for account ID which is<br>not registered.|
|"ORA:Quantity is not a multiple of lot size-<lot<br>size>"|When trying to place a quantity which is not a<br>multiple of lot size.|
|"ORA:Price is not a multiple of tick size-<tick<br>size>"|When trying to place an order  with a price which<br>is not a multiple of tick size.|
|"ORA:Disclosed quantity is not a multiple of lot<br>size-<lot size>"|When trying to place a disclosed quantity which is<br>not a multiple of lot size.|
|"ORA:Trigger price is not a multiple of tick size-<br><tick size>"|When trying to place an order  with a trigger price<br>which is not a multiple of tick size.|
|"ORA:Price is negative-<price>"|Trying to place order with negative price.|
|“ORA:Selected scrip details not found - <scrip>”|Trying to place an order for a certain scrip which<br>is there in Scrip master but due to some issue in<br>ORA, order gets rejected.|
|"ORA:Invalid User <user>"|Trying to place an order without user ID.|



Confidential [External] - Kambala Solutions Private Limited 

52 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|"ORA:Invalid Account <account>"|Trying to place an order without account ID.|
|---|---|
|"ORA:Source User is blank"|Trying to modify an order without source user ID.|
|"ORA:Exchange not enabled for Account<br><account>"|Trying to place an order for exchange segment<br>which is not enabled for that particular account<br>ID.|
|"ORA:Product not enabled for Account <account>"|Trying to place an order for a product which is not<br>enabled for that particular account ID.|
|"ORA:Exchange not enabled for User <user>"|Trying to place an order for exchange segment<br>which is not enabled for that particular user ID.|
|"ORA:Product not enabled for User <user>"|Trying to place an order for a product which is not<br>enabled for that particular user ID.|
|“ORA:Product not enabled on exchange<br><product>-<exch>”|Trying to place an order which is not enabled on<br>exchange.|
|“ORA:scrip master is DOWN ! - <scrip>”|Trying to place an order when scrip master is<br>down.|
|"ORA:process down get_client_details DOWN !"|When SilEntityAccount is down.|
|"ORA:Invalid input for get_client"|Version incompatibility with SilEntityAccount.|
|"ORA:Msg Build error from get_client"|Version incompatibility with SilEntityAccount.|
|"ORA:Misc  Error from get_client"|Miscellaneous error.|
|"ORA:process down get_user_details DOWN !"|When SilEntityAccount is down.|
|"ORA:Invalid input for get_user"|Version incompatibility with SilEntityAccount.|
|"ORA:Msg Build error from get_user"|Version incompatibility with SilEntityAccount.|



Confidential [External] - Kambala Solutions Private Limited 

53 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|"ORA:Misc  Error from get_user"|Miscellaneous error.|
|---|---|
|"ORA:Invalid input from scrip master"|Version incompatibility with SilEntityAccount.|
|"ORA:Msg Build error from scrip master"|Version incompatibility with SilEntityAccount.|
|"ORA:Misc  Error from scrip master"|Miscellaneous error.|
|“SAF:Red is down”|Trying to place an order when Red process is<br>down.|
|"SAF:Yel is down"|Trying to place an order when Yel process is<br>down.|
|"YEL:INVALID TRANSACTION TYPE"|Trying to place an order with transaction type<br>other than Buy or Sell.|
|"YEL:INVALID PRICE TYPE"|Trying to place an order with price type other than<br>supported order types.|
|"YEL:ORIGINAL ORDER ID IS NOT REQUIRED FOR<br>THE PLACE ORDER"|Trying to place an order with original order ID.|
|“RED:Price not found”|Placing a market order with price.|
|“RED:Missing profle for client”|Profle is not set for client.|
|“RED:No Holdings for client”|When client doesn’t have holdings.|
|"RED:Missing PROFILE for <Entity id> <ExchSeg><br><Segment> <Product>"|Trying to place an order for a client whose profle<br>doesn’t exist.|
|"RED: RULE: <Rule<br>name>,Current=<value1>,LowerCircuit=<value2>,U<br>pperCircuit=<value3> for <Entity id> <ExchSeg><br><Segment> <Product>"|Trying to place an order with price out of circuit<br>range.|
|"RED: RULE: <Rule|Trying to place an order which will exceed|



Confidential [External] - Kambala Solutions Private Limited 

54 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|name>,Current=<value1>,Set=<value2> for <Entity<br>id> <ExchSeg> <Segment> <Product>"|turnover limit.|
|---|---|
|"RED:<br>Margin,Shortfall=<value1>,Available=<value2> for<br><Entity id> <ExchSeg> <Segment> <Product>"|Trying to place an order with insufcient cash.|



### **7.2 MODIFY ORDER** 

|**ERROR MESSAGE**|**DESCRIPTION**|
|---|---|
|“ORA:Order number not found”|Trying to modify order number which do not exist.|
|“ORA:Please select an open order to modify”|Trying to modify completed/rejected order.|
|"YEL:INVALID PRICE TYPE"|Trying to modify an order with price type other<br>than supported order types.|
|"YEL:ORIGINAL ORDER ID IS MISSING FOR THE<br>MODIFY ORDER "|Trying to modify an order without original order ID.|



### **7.3 CANCEL ORDER** 

|**ERROR MESSAGE**|**DESCRIPTION**|
|---|---|
|“SAF:Select an open order to cancel"|Trying to cancel cancelled/rejected order.|
|"YEL:INVALID PRICE TYPE"|Trying to cancel an order with price type other<br>than supported order types.|
|"YEL:ORIGINAL ORDER ID IS MISSING FOR THE<br>CANCEL ORDER"|Trying to cancel an order without original order ID.|



#### <mark>Note:</mark> 

<mark>Quantity to Fill / Order Qty - This is the total qty to be flled for the order.</mark> 

<mark>Its Open Qty/Pending Qty plus Filled Shares (cumulative for the order) for the order. For new order flled shares will always be 0.</mark> 

Confidential [External] - Kambala Solutions Private Limited 

55 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

### **7.4 ORDER QTY** 

|**OPTIONS**<br>**DESCRIPTION**|
|---|
|Value<br>Qty in order path is in weights (and not LOTS) for all exchanges|
|Quantity to Fill / Order Qty - This is the total qty to be flled for the order.<br>Its Open Qty/Pending Qty plus Filled Shares (cumulative for the order) for the order.<br>For new order flled shares will always be 0|



### **7.5 CUSTOMER FIRM** 

|**OPTIONS**|**DESCRIPTION**|
|---|---|
|C|Client|
|P|Pro|



### **7.6 ORDER SOURCE TYPE** 

|**OPTIONS**|**DESCRIPTION**|
|---|---|
|MOB|MOBILE.|
|WEB|WEB APPLICATION.|
|CPPAPI|Noren CAPI|
|API|NSE :<br>https://nsearchives.nseindia.com/content/circular<br>s/INVG67858.pdf<br>https://nsearchives.nseindia.com/content/circular<br>s/INVG69255.zip<br>BSE :<br>https://www.bseindia.com/markets/MarketInfo/Di<br>spNewNoticesCirculars.aspx?page=20250723-41|



Confidential [External] - Kambala Solutions Private Limited 

56 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|MCX :|
|---|
|https://www.mcxindia.com/docs/default-<br>source/circulars/english/2025/july/mcxctcl36420<br>25-standard-operating-procedure---safer-<br>participation-of-retail-<br>inves4a474a4857fb64e3bdfdff00007acb35.pdf?s<br>fvrsn=eabc2e9e_0|
|NCDEX:|
|https://ncdex.com/public/uploads/circulars/SOP<br>%20for%20Safer%20participation%20of%20retail<br>%20investors%20in%20Algorithmic%20trading_17<br>53364013.pdf|



### **7.7 PRODUCT TYPE** 

|**PRODUCT**|**DESCRIPTION**|
|---|---|
|M|MARGIN|
|I|INRADAY|
|C|CAC|
|F|MTF|
|H|Cover Order|
|B|Bracket Order|



### **7.8 SEGMENT VALUES** 

|**SEGMENT**|**DESCRIPTION**|
|---|---|
|EQT|EQUITY|
|DER|DERIVATIVE|



Confidential [External] - Kambala Solutions Private Limited 

57 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|COM|COMMODITY|
|---|---|
|FX|CURRENCY|



### **7.9 EXCHANGE VALUES** 

|**EXCHANGE**|**DESCRIPTION**|
|---|---|
|NSE|Exchange NSE cash market|
|NFO|Exchange NSE Future/option market|
|BSE|Exchange BSE cash market|
|MCX|Exchange MCX Commodity|
|NCX|Exchange NCDEX Commodity|
|CDS|Exchange NSE currency market|
|BFO|Exchange BSE Future/option market|
|MCD|Exchange MCX-SX Currency|
|NCOM|Exchange NSE Commodity|
|BCOM|Exchange BSE Commodity|
|NSLB|Exchange NSE Security Lend/Borrow|
|BSLB|Exchange BSE Security Lend/Borrow|
|MFSS|Exchange NSE Mutual Fund|
|BSTAR|Exchange BSE Mutual Fund|
|NIE|Exchange NSE IFS|
|BIX|Exchange BSE IFS|
|NIPO|Exchange NSE IPO|



Confidential [External] - Kambala Solutions Private Limited 

58 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

### **7.10 ORDER TYPE VALUES** 

|**ORDER TYPES**|**VALUES**|
|---|---|
|Limit order|LMT , L|
|Market Order|MKT|
|Stop loss Limit|SL-LMT , SL|
|Stop loss Market|SL-MKT , SL-M|
|Spread Orders|DS|
|2 Legged Orders|2L|
|3 Legged Orders|3L|
|4 Legged Orders|4L|
|Auction Orders|AU|



### **7.11 SNO ORDER TYPE VALUES** 

|**ORDER TYPES**|**DESCRIPTION**|
|---|---|
|0|Proft Order|
|1|Loss Order|



### **7.12 EXCHANGE TYPES AND SUPPORTED ORDER TYPES** 

|**EXCHANGE**|**SUPPORTED  ORDER**<br>**TYPES**|**MODIFICATION ORDER**<br>**SUPPORTED**|
|---|---|---|
|NSE cash|LMT, MKT, SL-LMT, SL_MKT|YES|
|BSE cash|LMT, MKT, SL-LMT|YES|



Confidential [External] - Kambala Solutions Private Limited 

59 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|NSE F&O|LMT, MKT, SL-LMT, SL-MKT, DS,|YES|
|---|---|---|
||2L-IOC, 3L -IOC||



### **7.13 EXCHANGE TYPES AND SUPPORTED ORDER DURATIONS** 

|**EXCHANGE**|**SUPPORTED ORDER**<br>**DURATIONS**|**MODIFICATION OF**<br>**ORDER DURATION**<br>**SUPPORTED**|
|---|---|---|
|NSE cash|DAY, IOC|YES|
|BSE cash|DAY,IOC,EOS|YES|
|NSE F&O|DAY,IOC|YES|



### **7.14 ORDER STATUS** 

|**ORDER STATUS**|**REPRESENTATION1**|**REPRESENTATION2**|
|---|---|---|
|New Acknowledgement|n|New Ack|
|Pending new|A|Pending New|
|New open|0|New|
|Completed|2|Completed|
|Modify acknowledgement|m|Modify Ack|
|Pending replace|E|Pending Replace|
|Cancel acknowledgement|c|Cancel Ack|
|Pending cancel|6|Pending Cancel|
|Cancelled|4|Cancelled|



Confidential [External] - Kambala Solutions Private Limited 

60 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|Rejected|8|Rejected|
|---|---|---|
|Dropcopy|d|Dropcopy|
|Triggered|t|Triggered|
|Trigger pending|s|Trigger pending|
|Frozen|f|Frozen|
|Fill giveup|g|Fill giveup|
|AMO new | IPO New|b|AMO New | IPO New|
|AMO replaced|B|AMO Replaced|
|AMO cancelled|X|AMO Cancelled|



### **7.15 REPORT TYPE** 

|**REPORT TYPE**|**REPRESENTATION1**|**REPRESENTATION2**|
|---|---|---|
|New Acknowledgement|n|New Ack|
|Pending new|A|Pending New|
|New open|0|New|
|Fill|1|Fill|
|Modify acknowledgement|m|Modify Ack|
|Pending replace|E|Pending Replace|
|Replaced|5|Replaced|
|Cancel acknowledgement|c|Cancel Ack|
|Pending cancel|6|Pending Cancel|
|Cancelled|4|Cancelled|
|Rejected|8|Rejected|



Confidential [External] - Kambala Solutions Private Limited 

61 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|Replace reject|r|Replaced Reject|
|---|---|---|
|Cancel reject|x|Cancel Reject|
|Lapsed|l|Lapsed|
|Modify lapsed|p|Modify Lapsed|
|Cancel lapsed|q|Cancel Lapsed|
|Dropcopy|d|Dropcopy|
|Triggered|t|Triggered|
|Trigger pending|s|Trigger pending|
|Price Confrmation|u|Price Confrmation|
|Frozen|f|Frozen|
|AMO new | IPO New|b|AMO New | IPO New|
|AMO replaced |<br>IPO Replaced|B|AMO Replaced |<br>IPO Replaced|
|AMO cancelled|X|AMO Cancelled|
|AMO replace rejection |<br>IPO replace rejection|i|AMO replace rejection |<br>IPO replace rejection|
|AMO cancel rejection|y|AMO cancel rejection|



### **7.16 ORDER STATUS AND REPORT TYPE OVERVIEW** 

|**ORDERS**|**ORD_STATUS**|**REPORT_TYPE**|**STATUS**|
|---|---|---|---|
|Place Order|New Ack|New Ack|New Acknowledgement|
|Place Order|Pending new|Pending new|Pending new|
|Place Order|New|New|Order opened|
|Place MKT Order|New|Price Confrmation|Order opened (price<br>confrmation)|
|Place SL Order|Trigger pending|Trigger pending|Order Trigger Pending|
|Place SL Order|New|Triggered|Order Triggered|



Confidential [External] - Kambala Solutions Private Limited 

62 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|Place Order|Rejected|Rejected|Order rejected|
|---|---|---|---|
|Modify  Order|Modify Ack|Modify Ack|Modify acknowledgement|
|Modify  Order|Pending Replace|Pending Replace|Pending Replace|
|Modify  Order|New|Replaced|Modifcation success|
|Modify  Order|New|Replaced Reject|Modifcation failure|
|Cancel  Order|Cancel Ack|Cancel Ack|Cancel acknowledgement|
|Cancel  Order|Pending cancel|Pending cancel|Pending cancel|
|Cancel  Order|Cancelled|Cancelled|Cancel success|
|Cancel  Order|New|Cancel Reject|Cancel failure|
|Trade|New|Fill|Partial Trade|
|Trade|Completed|Fill|Complete Trade|
|Trade|Pending Replace|Fill|Pending Replace on Trade|
|Trade|Pending cancel|Fill|Pending Cancel on Trade|
|Place AMO Rejection|Rejected|Rejected|Rejected|
|Place AMO Success|AMO New |<br>IPO New|AMO New |<br>IPO New|AMO Recieved|
|Modify AMO Rejection|AMO New |<br>IPO New|AMO replace<br>rejection |<br>IPO replace rejection|AMO Rejected|
|Modify AMO Success|AMO New |<br>IPO New|AMO Replaced | IPO<br>Replaced|AMO Replaced|
|Cancel AMO Rejection|AMO New |<br>IPO New|AMO cancel rejection|AMO Cancel Rejection|
|Cancel AMO Success|AMO Cancelled|AMO Cancelled|AMO Cancelled|
|Place Order|Rejected|lapsed|Place Lapse|
|Modify  Order|New|Modify Lapsed|Modify Lapse|
|Cancel  Order|New|Cancel Lapsed|Cancel Lapse|



Confidential [External] - Kambala Solutions Private Limited 

63 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

Note : These some are major combinations we have come across, there can more such combination in volatile market / Race conditions and also Exchange protocol get updated quite often. Order status is displayed in the order book window and report type will pop out the current order's event information. 

### **7.17 DEFAULT VALUES** 

|**DATA TYPE**|**VALUE**|
|---|---|
|char*|NULLPTR|
|double|2.22507e-308 (double min)|
|short|-32768 (short min)|
|int|-2147483648 (int min)|
|long|-9223372036854775808 (long min)|



Note: Please use these minimum values accordingly while comparing it cross platform. Eg: Double we have used DBL_MIN [ std::numeric_limits<double>::min() ] in Centos 7.7 as per C++ standards. 

### **7.18 UNSUBSCRIPTION FIELD DESCRIPTION** 

|**Field**|**Values**|
|---|---|
|pStatus|SUCCESS|
||FAILURE|



### **7.19 tsOrderParams MANDATORY FIELDS** 

|**Field**|**Description**|**Mandatory**<br>**(Y / N)**|
|---|---|---|
|acTrdSymbol|Trading symbol|Y|



Confidential [External] - Kambala Solutions Private Limited 

64 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

||Example:<br>1. NSE<br>Trading symbol ACC-EQ<br>2. BSE<br>trading symbol ACC<br>3. NFO<br>Trading symbol<br>ACC30MAY24F<br>4. BFO<br>Trading symbol<br>ACC24MAYFUT||
|---|---|---|
|acExchSeg|Exchange Segment<br>Reference|Y|
|acTransType|Transaction Type<br>1. Buy B<br>2. Sell S|Y|
|acOrderType|Order Type | Price Type<br>Reference|Y|
|dTriggerPrice|TriggerPrice<br>If acOrderType = SL or<br>SL-LMT or SL-M or SL-MKT,<br>it is necessary to provide input for TriggerPrice<br>Reference|Y|
|acProduct|Product<br>Reference|Y|
|iBookLossPrice|BookLossPrice<br>If acProduct = H (Cover Order) or<br>If acProduct = B (Bracket Order), then<br>it is necessary to provide input for BookLossPrice.<br>Reference|Y|
|iBookProftPrice|BookProftPrice<br>If acProduct = B (Bracket Order), then it is necessary to<br>provide input  for BookProftPrice.<br>Reference|Y|
|acOrdDuration|Order Duration<br>Reference|Y|



Confidential [External] - Kambala Solutions Private Limited 

65 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|acAccountId|Investor User ID|Y|
|---|---|---|
|acUser|Investor User ID|Y|
|acOrdSrc|Order Source<br>Reference|Y|
|acCustomerFirm|Customer Firm<br>Reference|Y|
|lQuantity|Quantity<br>Numeric Value|Y|
|dPrice|Price<br>Reference|Y|
|acOrdRemarks|Order Remarks|Y|
|lDiscQuantity|Disclosure Quantity|Y|
|iAuctionNumber|AuctionNumber<br>when placing order in auction market trades need to<br>include auction number associated with that scrip as<br>mentioned in the feed data.|N|
|iLocationId|Location ID<br>If Location ID is 1, 3, 7,9 then it is necessary to provide<br>input for acAlgoId<br>Reference|N|
|acGuiOrdId|GUI Id<br>Unique characters must be assigned while placing,<br>modifying and canceling the Order to ensure precise<br>mapping of the specifc order at each stage of the<br>process.|N|
|acGuiOrgOrdId|Original GUI Order Id|N|
|acToken|Token|N|
|lCancelledSize||Ignore|
|acPan|PAN Number|N|
|dMktProtectionPrice|Market Protection Price|N|
|acVendorCode|Vendor Code|N|



Confidential [External] - Kambala Solutions Private Limited 

66 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|iTrailingPrice|Trailing Price|N|
|---|---|---|
|acSpreadTrdSymbol|Spread Trading Symbol|Ignore|
|acSpreadToken|Spread Token|Ignore|
|acExternalRemarks|Remarks<br>It is an order path echo back data, where the data is sent<br>will be returned in order updates as well, so that it can be<br>used at receiver side for their mapping purposes.|N|
|acAlgoName|Algo Name of Order|N|
|iSnoOrdType|Order Type of SNO Order<br>Reference|Ignore|
|acAlgoId|Algo ID of Order|N|
|acAlgoCategory|Algo Category of Order|N|
|acIpAddr|Client IP address|N|
|acChannel|Channel|N|
|acUserAgent|Client User-Agent|N|
|acAppInstallId|App Install Id|N|
|acExchUsrId|Exchange User Id|N|



#### Note: 

To illustrate with an example for BookLossPrice and BookProfitPrice: In the main leg of the transaction, 

quantity =1 price = 100 transaction type= B(Buy order) 

For a Cover Order,if the order gets traded it will generated 1 leg with order type as SL-LMT. 

In the first leg of a Cover Order: Assuming BLP(Book Loss Price)= 5 transaction type=S(Sell) 

Confidential [External] - Kambala Solutions Private Limited 

67 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

price type : SL- LMT trigger price becomes 100 - 5 = 95, price = Main leg price *0.01 - trigger price (95) For Bracket Order, if the order gets traded it will generated 2 leg, one with order type as SL-LMT for BLP and another with order type as LMT for BPP In the first leg of a Bracket Order: Assuming BLP(Book Loss Price)= 5 transaction type=S(Sell) price type : SL-LMT trigger price becomes 100 - 5 = 95, price = Main leg price *0.01 - trigger price (95) In the second leg: Assuming BPP(Book Profit Price)=10 transaction type=S(Sell) price becomes 100 + 10 =110 

### **7.20 tsModOrderParams MANDATORY FIELDS** 

|**Field**|**Description**|**Mandatory**<br>(Y / N)|
|---|---|---|
|acNorenOrdNum|Order Number<br>Order Number is obtained after Placing the order|Y|
|acOrdSrc|Order Source<br>Reference|Y|
|acOrderType|Order Type | Price Type<br>Reference|Y|
|dTriggerPrice|TriggerPrice<br>If acOrderType = SL or<br>SL-LMT or SL-M or SL-MKT,<br>it is necessary to provide input for TriggerPrice<br>Reference|Y|
|acProduct|Product<br>Only If the Product is H(Cover) and B(Bracket)|Y|



Confidential [External] - Kambala Solutions Private Limited 

68 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|**Field**|**Description**|**Mandatory**<br>(Y / N)|
|---|---|---|
||Reference||
|iBookLossPrice|BookLossPrice<br>If acProduct = H (Cover Order) or<br>If acProduct = B (Bracket Order), then<br>it is necessary to provide input for<br>BookLossPrice.<br>Reference|Y|
|iBookProftPrice|BookProftPrice<br>If acProduct = B (Bracket Order), then it is<br>necessary to provide input  for BookProftPrice.<br>Reference|Y|
|acOrdDuration|Order Duration<br>Reference|N|
|dPrice|Price<br>Reference|N|
|lQuantity|Quantity<br>Numeric Value|N|
|acGuiOrdId|GUI Id|N|
|acGuiOrgOrdId|Original GUI Order Id<br>It is essential to provide previously assigned<br>value of GuiOrdId to acGuiOrgOrdId in order to<br>maintain consistency throughout processing the<br>order.|N|
|acToken|Token|N|
|lDiscQuantity|Disclosure Quantity|N|



Confidential [External] - Kambala Solutions Private Limited 

69 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|**Field**|**Description**|**Mandatory**<br>(Y / N)|
|---|---|---|
|dMktProtectionPrice|Market Protection Price|N|
|iTrailingPrice|Trailing Price|N|
|acExternalRemarks|Remarks<br>Unique<br>characters must be assigned|N|
|acIpAddr|Client IP address|N|
|acChannel|Channel|N|
|acUserAgent|Client User-Agent|N|
|acAppInstallId|App Install Id|N|



### **7.21 CANCEL ORDER MANDATORY FIELDS** 

|**Field**|**Description**|**Mandatory**<br>(Y/N)|
|---|---|---|
|acNorenOrdNum|Order Number<br>Order Number is obtained after<br>Placing the order|Y|
|acOrdSrc|Order Source<br>Reference|Y|
|pcUser|Investor User ID|Y|
|acGuiOrdId|GUI Id|N|
|acGuiOrgOrdId|Original GUI Order Id<br>It is essential to provide previously|N|



Confidential [External] - Kambala Solutions Private Limited 

70 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|**Field**|**Description**|**Mandatory**<br>(Y/N)|
|---|---|---|
|acNorenOrdNum|Order Number<br>Order Number is obtained after<br>Placing the order|Y|
||assigned value of GuiOrdId to<br>acGuiOrgOrdId in order to maintain<br>consistency throughout processing<br>the order.||
|acExternalRemarks|Remarks<br>Unique<br>characters must be assigned|N|
|acIpAddr|Client IP address|N|
|acChannel|Channel|N|
|acUserAgent|Client User-Agent|N|
|acAppInstallId|App Install Id|N|



### **7.22 tsOrderUpdate Structure** 

|**Field**|**Description**|
|---|---|
||tsOrderParams sOrderParams|
|dAvgPrice|The average price at which the order , or part of it<br>was actually executed.|
|lFilledShares|Total Traded quantity|
|lUnflledSize|Total Quantity which is not traded|
|acNorenOrdNum|Noren Order Number|
|acReqId|This feld represents the number of requests made<br>for a specifc NorenOrderNumber.|



Confidential [External] - Kambala Solutions Private Limited 

71 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

||Example :<br>when an order is initially placed, acReqId is set to<br>**1**.  Each subsequent modifcation or cancellation<br>request**increments**this value by**1**.<br>However, if a**rejection**occurs, Request Id does<br>not increment and it retains its  previous value (i.e,<br>if it was**1**, it remains as**1 instead of becoming 2**)|
|---|---|
|acExchOrdId|Exchange Order Number|
|acText|Additional comments or notes added to an order.|
|cStatus|Status of the Order|
|acOrdStatus|Status of the Order|
|acNorenUpdateTime|Noren Update time|
|lNorenUpdateTimeEpoch|Noren Update time in seconds<br>This feld updates on every order update in<br>seconds|
|lNorenUpdateTimeNanoSec|Noren Update time in nanoseconds<br>This fled updates on every order update in<br>nanoseconds|
|acExchTime|Exchange Time|
|lExchTimeEpoch|Exchange time in Seconds<br>This feld updates with every order update<br>received from exchange|
|lExchTimeNanoSec|Exchange time in nanoseconds<br>This  feld updates on every order update from<br>exchange in nanoseconds<br>Reference|
|acOrgExchTime|The original time when exchange received the<br>order.<br>Reference|
|acRejectionBy|Rejection By|
|acOrderGenType|Is AMO order or not|
|acSyomOrderId|Synthetic order id for child leg|



Confidential [External] - Kambala Solutions Private Limited 

72 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|acNorenTimeSec|Noren Time in Seconds|
|---|---|
|lNorenTimeSecEpoch|Noren Time in Seconds<br>This feld denotes the time at which OMS received<br>the order, and it updates whenever the order is<br>modifed or cancelled|
|acNorenTimeMiliSec|Noren Time in Milliseconds|
|lNorenTimeNanoSec|Noren Time in Nano Seconds<br>This denotes time at which OMS received the<br>order and it updates whenever the order is<br>modifed or cancelled in nanoseconds|
|acPan|PAN Number|
|acReportType|Report Type of Order|
|cRepTyp|Report Type of Order|
|acRejReason|Reason for Rejection|
|lRejQty|Rejected Quantity|
|acRejOrdSrc|Indicates the source from which the order was<br>rejected|
|acRejPriceType|Indicates which price type was rejected.|
|dRmsPrice|Price sent to Red validation|
|lBasketId|Basket Id Of Order|
|acExchUsrInfo|Exchange User Info|
|acOrgOrdSrc|Original Order source|
|acRegion|Region|
|acFamilyId|Family ID|
|acExchUsrId|Exchange User Id|



### **7.23 tsMultiLegParams MANDATORY FIELDS** 

|**Field**|**Description**|**Mandatory**|
|---|---|---|
|||(Y/N)|



Confidential [External] - Kambala Solutions Private Limited 

73 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|**Field**|**Description**|**Mandatory**<br>(Y/N)|
|---|---|---|
|acOrderType = 2L|Reference|Y|
|acTrdSymbol_Leg2|Trading symbol<br>Example:<br>1. NSE<br>Trading symbol ACC-EQ<br>2. BSE<br>trading symbol ACC<br>3. NFO<br>Trading symbol<br>ACC30MAY24F<br>4. BFO<br>Trading symbol<br>ACC24MAYFUTl|Y|
|acTransType_Leg2|Transaction Type<br>1. Buy B<br>2. Sell S|Y|
|lQuantity_Leg2|Quantity<br>Numeric Value|Y|
|dPrice_Leg2|Price<br>Reference|Y|
|lDiscQuantity_Leg2|Disclosure Quantity|Y|
|acToken_Leg2|Token|Ignore|
|acOrderType = 3L|Reference|Y|
|acTrdSymbol_Leg3|Trading symbol|Y|



Confidential [External] - Kambala Solutions Private Limited 

74 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|**Field**|**Description**|**Mandatory**<br>(Y/N)|
|---|---|---|
||Example:<br>1. NSE<br>Trading symbol ACC-EQ<br>2. BSE<br>trading symbol ACC<br>3. NFO<br>Trading symbol<br>ACC30MAY24F<br>4. BFO<br>Trading symbol<br>ACC24MAYFUT||
|acTransType_Leg3|Transaction Type<br>1. Buy B<br>2. Sell S|Y|
|lQuantity_Leg3|Quantity<br>Numeric Value|Y|
|dPrice_Leg3|Price<br>Reference|Y|
|lDiscQuantity_Leg3|Disclosure Quantity|Y|
|acToken_Leg3|Token|Ignore|



### **7.24 tsAddHoldings Mandatory Field** 

|**FIELD**|**DESCRIPTION**|**MANDATORY**<br>**(Y/N)**|
|---|---|---|
|acAccountId|Investor Account ID|Y|
|acProduct|Product|Y|



Confidential [External] - Kambala Solutions Private Limited 

75 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

||Reference||
|---|---|---|
|iExchSegSize|Exchange Segment size<br>Numeric Value|Y|
|ppExchSeg|Exchange Segment<br>Reference|Y|
|iTokenSize|Token Size<br>Numeric Value|Y|
|ppToken|Token|Y|
|acUserId|Investor User ID|Y|
|acBrokerId|Broker ID|Y|
|bIsCollateral|IsCollateral<br>value :<br>true/false<br>This is a collateral indicator that specifes whether collateral<br>benefts are to be given or not|Y|
|dQuantity|Quantity / Holding quantity<br>Numeric Value|N|
|dCollateralQty|Collateral Quantity<br>pledged Quantity|N|
|dBrokerCollateralQty|BrokerCollateral Quantity<br>Non sellable Quantity, but collateral beneft will be given|N|
|dDpHoldQty|Dp Holding Quantity<br>Sellable Quantity.<br>Example :<br>For non-POA clients, the sellable quantity will be refected in<br>DP holdings once the EDIS form has been submitted|N|
|dBenfHoldQty|Benefciary holding quantity<br>sellable qty|N|
|dUnplgdHoldQty|Unpledged holding quantity<br>sellable qty|N|
|iCollateralMode|Collateral Mode|N|



Confidential [External] - Kambala Solutions Private Limited 

76 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

||Value :<br>0 ->close price<br>1->LTP<br>2 ->WC||
|---|---|---|
|dHairCut|HairCut<br>Percentage of fees paid to broker|N|
|dClosePrice|Close Price|N|
|dBrokerHairCut|Broker HairCut<br>Percentage fees for Broker collateral|N|
|dUploadPrice|Upload Price /Actual price|N|
|acInterOPKey|Interop Key|N|
|acInterOPExchSeg|Interop Exchange Segment|N|



### **7.25 tsModHoldings MANDATORY FIELDS** 

|**FIELD**|**DESCRIPTION**|**MANDATORY**|
|---|---|---|
|acAccountId|Investor Account ID|Y|
|acProduct|Product<br>Reference|Y|
|iExchSegSize|Exchange Segment size<br>Numeric Value|Y|
|ppExchSeg|Exchange Segment<br>Reference|Y|
|iTokenSize|Token Size<br>Numeric Value|Y|
|ppToken|Token|Y|
|acUserId|Investor User ID|Y|
|acBrokerId|Broker ID|Y|
|dQuantity|Quantity / Holding quantity<br>Numeric Value|N|



Confidential [External] - Kambala Solutions Private Limited 

77 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|dCollateralQty|Collateral Quantity<br>Numeric Value|N|
|---|---|---|
|dBrokerCollateralQty|BrokerCollateral Quantity<br>Numeric Value|N|
|dDpHoldQty|Dp Holding Quantity<br>Numeric Value|N|
|dBenfHoldQty|Benefciary holding quantity<br>Numeric Value|N|
|dUnplgdHoldQty|Unpledged holding quantity<br>Numeric Value|N|
|acInterOPKey|Interop Key|N|
|acInterOPExchSeg|Interop Exchange Segment|N|



### **7.26 tsAbsIsinHoldings MANDATORY FIELDS** 

|**FIELD**|**DESCRIPTION**|**MANDATORY**|
|---|---|---|
|acAccountId|Investor Account ID|Y|
|acProduct|Product<br>Reference|Y|
|acUserId|Investor User ID|Y|
|acBrokerId|Broker ID|Y|
|acIsin|ISIN|Y|
|dQuantity|Quantity / Holding quantity<br>Numeric Value|N|
|dCollateralQty|Collateral Quantity<br>Numeric Value|N|
|dBrokerCollateralQty|BrokerCollateral Quantity<br>Numeric Value|N|
|dEqtBrokerCollateralQty|Equity BrokerCollateral Quantity<br>Numeric Value|N|



Confidential [External] - Kambala Solutions Private Limited 

78 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|dDerBrokerCollateralQty|Derivative BrokerCollateral Quantity<br>Numeric Value|N|
|---|---|---|
|dFxBrokerCollateralQty|Fx BrokerCollateral Quantity<br>Numeric Value|N|
|dComBrokerCollateralQty|Commodity BrokerCollateral Quantity<br>Numeric Value|N|
|dDpHoldQty|Dp Holding Quantity<br>Numeric Value|N|
|dBenfHoldQty|Benefciary holding quantity<br>Numeric Value|N|
|dUnplgdHoldQty|Unpledged holding quantity<br>Numeric Value|N|
|iCollateralMode|Collateral Mode<br>Value :<br>0 ->close price<br>1->LTP<br>2 ->WC|N|
|dHairCut|HairCut|N|
|dClosePrice|Close Price|N|
|dBrokerHairCut|Broker HairCut|N|
|dUploadPrice|Upload Price /Actual price|N|
|dEpiQty|Epi Quantity|N|



### **7.27** **<mark>tsViewHoldings Structure</mark>** 

|**FIELD**|**DESCRIPTION**|
|---|---|
|pExchSeg1|Exchange Segment 1|
|pExchSeg2|Exchange Segment 2|
|pExchSeg3|Exchange Segment 3|
|pToken1|Token 1|



Confidential [External] - Kambala Solutions Private Limited 

79 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|pToken2|Token 2|
|---|---|
|pToken3|Token 3|
|pAccountId|Account ID|
|pProduct|Product|
|pCollateralType|Collateral Mode|
|dClosePrice|Close Price|
|dUploadPrice|Upload Price|
|dT1UploadPrice|T1 Upload Price|
|dHairCut|Hair Cut|
|dCollateralQty|Collateral Quantity|
|dCollUpdateQty|Broker Collateral Quantity|
|dHoldUpdateQty|DP Holding Quantity|
|dWithheldHoldQty|Benefciary holding quantity|
|dQty|Holding Quantity|
|dUsedQty|Used Quantity|
|dT1Qty|T1 Holding Quantity|
|dNpoaQty|Non POA DISP QTY|
|dT1NpoaQty|T1 Non POA DISP QTY|
|dUnplgdQty|Unpledged holding quantity|
|dEQTCollUpdateQty|EQT Broker Collateral Quantity|
|dCOMCollUpdateQty|COM Broker COllateral Quantity|
|dBrokerHairCut|Broker Hair cut|
|bIsCollateral|Is Collateral|
|dEpiQty|T1 EPI Quantity|
|acInterOPKey|Interop Key|
|acInterOPExchSeg|Interop Exchange Segment|



Confidential [External] - Kambala Solutions Private Limited 

80 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

### **7.28 ERROR CODE AND ERROR DESCRIPTION** 

|**Error Code**|**Error Description**|
|---|---|
|0|success|
|1|Unknown error|
|2|Process has not started properly|
|3|Order Broker is down. please contact the administrator|
|4|Request Broker is down. please contact the administrator|
|5|Feed Broker is down. please contact the administrator|
|6|Order Switch is down. please contact the administrator|
|7|User not logged in|
|8|Input Serialize failed|
|9|misc error|
|10|Invalid User|
|11|Invalid Account|
|12|Invalid Broker|
|13|Invalid Password|
|14|Invalid Order Number|
|15|Invalid Exchange|
|16|Invalid Symbol|
|17|Invalid Product|
|18|Invalid Input|
|19|Mismatched BrokerId|
|20|Invalid GTT id|
|21|Invalid OCO id|
|22|lQtyToFill cannot be zero|
|23|Invalid Order Type|
|24|Unknown Request|



Confidential [External] - Kambala Solutions Private Limited 

81 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|25|AlgoId is mandatory for given LocationId|
|---|---|
|26|No Data|



### **7.29 tsCallbackError PARAMETERS** 

|**PARAMETER**|**VALUE**|
|---|---|
|ErrorCode ErrCode|Reference|
|ApiRequest Api|Reference|



### **7.30 API REQUEST AND CORRESPONDING API CALL** 

|**ApiRequest**|**Corresponding API CALL**|
|---|---|
|0|GetOrders|
|1|GetOrdersAcct|
|2|GetAllOrders|
|3|GetAllGroupOrders|
|4|TradeHistory|
|5|TradeHistoryAcct|
|6|AllTradeHistory|
|7|AllGroupTradeHistory|
|8|GetAllClients|
|9|GetPositions|
|10|GetAllGroupPositions|
|11|GetAllPositions|
|12|GetAllSymbols|
|13|GetGroupSettings|
|14|GetRmsLimits|



Confidential [External] - Kambala Solutions Private Limited 

82 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|15|GetAllRmsLimits|
|---|---|
|16|GetOrderMargin|
|17|GetOrderMargin2|
|18|GetIndexNames|
|19|GetProductList|
|20|GetUserProfle|
|21|SecurityInfo|
|22|OrderHistory|
|23|ViewHoldings|
|24|GetTopnKeys|
|25|GetTopnValues|
|26|GetAllVwapData|
|27|GetScripDetails|
|28|GetMarketStatus|
|29|GetExchangeMessages|
|30|GetBasketMargin|
|31|GetWithdrawalAmt|
|32|WithdrawFunds|
|33|WithdrawFunds2|
|34|IpoList|
|35|IpoOrderBook|
|36|MfOrderBook|
|37|GetAllOCOOrders|
|38|GetOCOOrders|
|39|GetOCOOrdersAcct|
|40|GetGTTOCOOrders|
|41|GetAllGTTOrders|



Confidential [External] - Kambala Solutions Private Limited 

83 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|42|GetGTTOrders|
|---|---|
|43|GetGTTOrdersAcct|
|44|GetAllTriggeredOCOOrders|
|45|GetTriggeredOCOOrders|
|46|GetTriggeredGTTOCOOrders|
|47|GetAllTriggeredGTTOrders|
|48|GetTriggeredGTTOrders|
|49|GetEquitySipOrder|
|50|ViewMfHoldings|
|51|GetBrokerage|
|52|GetAmoStatus|
|53|PayinStatusVerify|
|54|PayoutStatusVerify|
|55|GetHSToken|
|56|UpdateBlockAmount|
|57|GetOptimizedBasketSequence|
|58|FreezeAccount|
|59|DeFreezeAccount|
|60|GetMasterMsg|
|61|GetPositionConv|
|62|GetGroupPositionConv|
|63|GetExternalRemarks|
|64|GetOrderNumber|
|65|GetOrderNumberByGui|
|66|GetTrailingOrdersAcct|
|67|GetIceBergOrdersAcct|
|68|CancelWithdrawFunds|



Confidential [External] - Kambala Solutions Private Limited 

84 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|69|PendingWithdrawFunds|
|---|---|
|70|GetOptCalc|
|71|Admin_Login|
|72|PlaceOrder|
|73|PlaceMultiLegOrder|
|74|PlaceAfterMktOrder|
|75|PlaceAfterMktMultiLegOrder|
|76|IpoPlaceOrder|
|77|MfPlaceOrder|
|78|ModifyOrder|
|79|AfterMktModifyOrder|
|80|IpoModifyOrder|
|81|MfModifyOrder|
|82|CancelOrder|
|83|IpoCancelOrder|
|84|MfCancelOrder|
|85|ValidateUidPwd|
|86|PartialPosConv|
|87|ChangePassword|
|88|PlaceGTT|
|89|PlaceOCO|
|90|ModifyGTT|
|91|ModifyOCO|
|92|CancelGTT|
|93|CancelOCO|
|94|PlaceEquitySipOrder|
|95|ModifyEquitySipOrder|



Confidential [External] - Kambala Solutions Private Limited 

85 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|96|CancelEquitySipOrder|
|---|---|
|97|PlaceTrailingOrder|
|98|PlaceIceBergOrder|
|99|ModifyIceBergOrder|
|100|CancelIceBergOrder|
|101|GetGroupId|
|102|EntityCancelOrder|
|103|ExitCoverOrder|
|104|ExitBracketOrder|
|105|RegenerateCoverOrder|
|106|RegenerateBracketOrder|
|107|AddHoldings|
|108|AddT1Holdings|
|109|ModifyHoldings|
|110|PublishAbsIsinHoldings|
|111|HoldingsUpdateSubscribe|
|112|PositionAdminSubscribe|
|113|OrderAdminSubscribe|
|114|SetGroupSettings|
|115|Subscribe|
|116|AddFunds|
|117|GetWithdrawFundsReport|
|118|AddMfHoldings|
|119|BlockUser|
|120|SqrOffEntity|
|121|GetOptionCalc|
|122|Client_Logout|



Confidential [External] - Kambala Solutions Private Limited 

86 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

|123|GetEquitySipOrderAcct|
|---|---|
|124|getAllAuctionSymbols|
|125|OfsPlaceOrder|
|126|OfsModifyOrder|
|127|OfsCancelOrder|
|128|OfsOrderHistory|
|129|OfsOrderBook|
|130|GetAllOfsOrders|
|131|GetAllIpoOrders|
|132|PauseEquitySipOrder|
|133|ResumeEquitySipOrder|
|134|GetMaxBlockAmt|
|135|GetDprThresholdDetails|
|136|GetEquitySipExpiredOrder|
|137|GetAllDprThresholdAlerts|
|138|GetISINDprThresholdAlerts|



Confidential [External] - Kambala Solutions Private Limited 

87 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

## **8 TIMESTAMP ADJUSTMENT RULE** 

<mark>For some exchanges, the timestamp felds 'lExchTimeNanoSec' and 'acOrgExchTime' need to adjusted by adding 10 years to refect the correct time.</mark> 

|**EXCHANGE LIST**|**FIELD NAME**|**TIMESTAMP**|
|---|---|---|
|NSE|lExchTimeNanoSec|ADD 10 Years|
|NFO|||
|CDS|acOrgExchTime|ADD 10 Years|
|SLBM<br>NIE<br>NIC<br>NCOM|||



**Note:** Use the last 9 digits to interpret the nanosecond. For complete date, add 10 years (accounting for leap years as well) 

Confidential [External] - Kambala Solutions Private Limited 

88 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

## **9 APPLICABLE LOCATION ID** 

|**LOCATION ID**|**DESCRIPTION**|
|---|---|
|0|Non-Algorithmic Order|
|1|Algorithmic Order|
|2|DMA Non-Algorithmic Order|
|3|DMA with Algo Trading|
|4|SOR|
|5|MOBILE [Order Source : MOB]|
|6|SOR with DMA  Non-Algo|
|7|SOR DMA with Algo|
|8|IBT [Order Source : WEB]|
|9|SOR with Algo Order|
|10|RMS square-off Order|
|11|After Market order(AMO)|
|12|Basket Order|
|13|Batch Upload|



#### **Note:** 

1. The iLocationId field is available in the tsOrderParams structure while calling the PlaceOrder API, and you can determine whether it is algo or non-algo by comparing it with the acExchUsrInfo field in the tsOrderUpdate structure received in the OrderAdminSubscribe response. 

2. Location IDs(iLocationId) from 0 to 10 were already handled internally by our OMS, so there is no need to send them. However, if you insist on sending any respective 

iLocationId, you may do so, and they will be validated by our OMS prior sending it to the exchange. 

3. If the  Order Source(acOrdSrc) is set as MOB or WEB the respective iLocationId (5 or 8) will be handled at our end,  In such cases, the Location ID should not be explicitly provided; which retains it's initial value i.e INT_MIN. 

Confidential [External] - Kambala Solutions Private Limited 

89 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

4. For iLocationId 11, if AMO orders are handled by the client, iLocationId 11 must be sent; otherwise, when using Kambala-side AMO orders (pushed AMO), the iLocationId can be ignored. 

5. Algo ID (acAlgoId) field  is mandatory for the iLocationId is  1, 3, 7, or 9; however, 3, 7, and 9 are not used by retail brokers. 

6. If the acOrdSrc is API, then the acAlgoId field is mandatory. 

Confidential [External] - Kambala Solutions Private Limited 

90 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

## **10 Strategic Instance Segmentation for API High-Performance** 

To guarantee millisecond execution even during peak volatility, we use Functional Isolation. 

By giving high-frequency trades their own dedicated "Fast Lane," we ensure that critical orders are never stuck in a queue behind background data requests. 

This eliminates internal congestion and keeps your most important transactions moving at the speed of the market. 

### **10.1 The Multi-Tier Architecture** 

#### 10.1.1. **The Transactional "Fast Lane" (Critical) Focusing on Core Trading Actions.** 

- Operations: Placing, modifying, and canceling orders (Normal, AMO, GTT) + Realtime Margin checks. 

- Business Goal: Zero-delay execution. By isolating this tier, we ensure that "Buy/Sell" orders are processed instantly, even during peak market volatility. 

#### 10.1.2. **The Real-Time "Streaming Lane" (High Volume) Focusing on Live Market Updates.** 

- Operations: Order & Trade Book updates, Position tracking, and Recovery syncs. 

- Business Goal: Continuous visibility. This tier handles the massive "upstream" data flow of market updates without putting a load on the order placement engine. 

#### 10.1.3. **The Informational "Service Lane" (General Purpose) Focusing Account & Metadata.** 

- Operations: RMS Limits, Scrip Details (Master Data), and Alert Messages. 

- Business Goal: Heavy-lift efficiency. Large data payloads (like downloading a full instrument list) stay in this lane so they don't consume the memory or bandwidth needed for active trading. 

### **10.2 Key Technical Advantages** 

- Zero "Order Lag": By separating "Writes" (Placing an order) from "Reads" 

Confidential [External] - Kambala Solutions Private Limited 

91 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

(Checking scrip details), we eliminate resource competition. Your order engine stays fast because it isn't waiting on a database to finish fetching a long list of alerts. 

- Volatilty-Ready Scaling: During a market crash or surge, Streaming Lane traffic explodes. With this setup, you can scale your streaming servers without needing to touch or risk the stability of your Order Placement servers. 

- Bulletproof Reliability: If the "Service Lane"  slows down due to a heavy data query, it acts as a "Circuit Breaker." The user might see a slight delay on receiving their Limits setting, but their ability to exit a position or place a trade remains unaffected. 

Confidential [External] - Kambala Solutions Private Limited 

92 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

## **11 Note:** 

New changes in the document is <mark>Highlighted</mark> in yellow. Attention required in the document is <mark>Highlighted</mark> in red. 

Confidential [External] - Kambala Solutions Private Limited 

93 of  94 

**Orders,Positions, and Holdings API  v2.20.2** 

## **12 Noren Configuration XML file content** 

<root> <Client_Name>APITest@Server</Client_Name> <IP> <ip_address>uat.kambala.co.in</ip_address> <ip_port>87001</ip_port> </IP> <License> <address_port>tcp://uat.kambala.co.in:9600</address_port> </License> <Broker> <ord_broker>ORDBROKER</ord_broker> <req_broker>REQBROKER</req_broker> <feed_broker>BRDBROKER</feed_broker> </Broker> 

<DisConn> <KeepAliveMode>1</KeepAliveMode> <KeepAliveIdleTimeout>5</KeepAliveIdleTimeout> <ProbeCount>2</ProbeCount> <ProbeInterval>5</ProbeInterval> <UserTimeout>14990</UserTimeout> </DisConn> 

<lic_code>-----WILL BE GIVEN ON DEMAND----</lic_code> </root> 

The following configurations control the disconnections in CAPI: 

1) KeepAliveMode -  indicates that idle-mode monitoring is enabled. 

2) KeepAliveIdleTimeout - defines the idle time (in seconds) after which CAPI initiates the first handshake attempt. 

- 3) ProbeCount - specifies the number of handshake probes to be sent 

- 4) ProbeInterval - sets the interval (in seconds) between each probe attempt. 

5) UserTimeout - represents the maximum time (in milliseconds) within which, if no response is received, CAPI will trigger a disconnect callback. 

##### **<mark>Note: Unique Client_Name to be for every instance</mark>** 

Confidential [External] - Kambala Solutions Private Limited 

94 of  94 

