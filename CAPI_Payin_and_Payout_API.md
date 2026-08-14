Payin and Payout API
v2.18.0
Jul 31, 2026
Kambala Solutions Private Limited

Payin and Payout API v2.18.0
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
Document Name Payin and Payout APIs
Document Code KSPL_Payin and Payout API_001
Document Information API used for handling Payout and payout requests
Version v2.18.0
Owner KSPL IT
Classification Confidential [External]
Confidential [External] - Kambala Solutions Private Limited 2 of 18

Payin and Payout API v2.18.0
Document Version History
Version Date Author Changes Approved By
v2.16.1 Sep 11, 2025 Jyothi GetPendingWithdrawFunds function name Rohith
changed to GetWithdrawFundsReport.
v2.16.0 Aug 29, 2025 Jyothi Withdrawal Funds Rohith
Confidential [External] - Kambala Solutions Private Limited 3 of 18

Payin and Payout API v2.18.0
Table of Contents
1 API CALLS .......................................................................................................6
1.1 ADD FUNDS.....................................................................................................6
1.2 PAYIN STATUS VERIFY.....................................................................................7
1.3 SUBSCRIBE PAYIN UPDATE..............................................................................8
1.4 UNSUBSCRIBE PAYIN UPDATE.........................................................................8
1.5 FUNDS UPDATE SUBSCRIBE............................................................................8
1.6 FUNDS UPDATE UNSUBSCRIBE.......................................................................8
1.7 GET WITHDRAWAL AMOUNT...........................................................................9
1.8 WITHDRAW FUNDS........................................................................................10
1.9 WITHDRAW FUNDS2 ....................................................................................11
1.10 CANCEL WITHDRAW FUNDS..........................................................................12
1.11 PAYOUT STATUS VERIFY...............................................................................13
1.12 GET WITHDRAW FUNDS REPORT..................................................................13
1.13 SUBSCRIBE PAYOUT UPDATE........................................................................14
1.14 UNSUBSCRIBE PAYOUT UPDATE....................................................................14
2 Front-End Flow for Payout..............................................................................15
2.1 Max Payout Amount display...........................................................................15
2.2 Initiating Withdrawal......................................................................................15
3 ANNEXURE......................................................................................................16
3.1 ADD FUNDS MANDATORY FIELDS.................................................................16
Confidential [External] - Kambala Solutions Private Limited 4 of 18

Payin and Payout API v2.18.0
3.2 WITHDRAW FUNDS2 MANDATORY FIELDS....................................................16
3.3 TRANSACTION STATUS ................................................................................17
3.4 WITHDRAW FUNDS MANDATORY FIELDS......................................................17
3.5 UNSUBSCRIPTION FIELD DESCRIPTION.........................................................17
Confidential [External] - Kambala Solutions Private Limited 5 of 18

Payin and Payout API v2.18.0
1 API CALLS
1.1 ADD FUNDS
[connects to Request Broker]
Required function params
Function:
AddFunds(void * pEchoBackData,
char * pInvAcctId,
long lTranRefNumber,
char * pInvUserId,
double dAmount,
char * pBrokerId,
char * pRemarks,
char * pBankName,
char * pSegment,
char * pExch_seg,
char * pProduct );
Response Routine:
int AddFundResponse(char * pStatus,
char * pRemarks,
void * pEchoBackData);
Field Values Description
pStatus OK ADD FUND SUCCESS
NOT_OK ADD FUND FAILURE
pRemarks Error message
1.1.1. ERROR MESSAGE DESCRIPTION
Confidential [External] - Kambala Solutions Private Limited 6 of 18

Payin and Payout API v2.18.0
pRemarks code Description
-100 duplicate_transaction
-101 RED rejection
-102 parse_error
-105 request_under_process
-108 NEMR rejection
5 no data
1.1.1.1 Code Snippet :
1 pNorenControl->AddFunds((char*)"pEchoBackData",
2 (char*)"JYOTHI",(char*)"20240360000014",(char*)"JYOTHI",
3 100,(char*)"KSPL",nullptr,nullptr,nullptr,nullptr,
nullptr);
1.2 PAYIN STATUS VERIFY
[connects to Request Broker]
Function:
int PayinStatusVerify(void * pEchoBackData,
long lTranRefNumber,
char * pInvAccountId,
char * pInvUser,
char * pVendor); // All function params are mandatory
Response Routine:
int PayinStatusStart(void * pEchoBackData);
int PayinStatusResponse(void * pEchoBackData,
tsPayinStatusRespParams * pPayinStatus);
int PayinStatusEnd(void * pEchoBackData);
1.2.1.1 Code Snippet :
Confidential [External] - Kambala Solutions Private Limited 7 of 18

Payin and Payout API v2.18.0
1 pNorenControl->PayinStatusVerify(
2 (char*)"pEchoBackData",20240360000002,(char*)"JYOTHI",
3 (char*)"JYOTHI", (char*)"RAZOR_PAY2");
1.3 SUBSCRIBE PAYIN UPDATE
[connects to Request Broker]
Function:
int PayInUpdateSubscribe(void * pEchoBackData);
Response Routine:
int PayInUpdate(char * pAccountId,
char * pSrcUserId,
char * pSrcBrokerId,
double dPayIn,
void * pEchoBackData);
1.4 UNSUBSCRIBE PAYIN UPDATE
[connects to Request Broker]
Function:
int PayInUpdateUnSubscribe(void * pEchoBackData);
Response Routine:
int PayInUpdateUnSubscribeResponse(char * pStatus,
void * pEchoBackData); //pStatus Description
1.5 FUNDS UPDATE SUBSCRIBE
[connects to Request Broker]
Function:
int FundsUpdateSubscribe(void * pEchoBackData);
Response Routine:
int FundsUpdate(tsFundsUpdatesParams * pFundsUpdatesParams,
void * pEchoBackData);
1.6 FUNDS UPDATE UNSUBSCRIBE
Confidential [External] - Kambala Solutions Private Limited 8 of 18

Payin and Payout API v2.18.0
[connects to Request Broker]
Function:
int FundsUpdateUnSubscribe(void * pEchoBackData);
Response Routine:
int FundsUpdateUnSubscribeResponse(char * pStatus,
void * pEchoBackData); //pStatus Description
1.7 GET WITHDRAWAL AMOUNT
[connects to Request Broker]
Required function params
Returns the eligible payout amount for the selected account.
Function:
GetWithdrawalAmt(void * pEchoBackData,
char * pBrokerId,
char * pAccountId,
char * pSegment,
char * pExchSeg,
char * pProduct);
Response Routine:
int GetWithdrawalAmtStart(void * pEchoBackData);
int GetWithdrawalAmtResponse(double MaxWithdrawalAmt,
void * pEchoBackData);
int GetWithdrawalAmtEnd(void * pEchoBackData);
Code Snippet :
1 pNorenControl->GetWithdrawalAmt((char*)"pEchoBackData",
2 (char*)"KSPL",(char*)"JYOTHI",nullptr, nullptr, nullptr);
1.7.1. GET WITHDRAWAL AMOUNT MANDATORY FIELDS
FIELD DESCRIPTION MANDATORY
(Y/N)
pAccountId Investor Account ID Y
Confidential [External] - Kambala Solutions Private Limited 9 of 18

Payin and Payout API v2.18.0
FIELD DESCRIPTION MANDATORY
(Y/N)
pBrokerId Broker Id Y
pSegment Segment N
pExchSeg Exchange Segment N
pProduct Product N
1.8 WITHDRAW FUNDS
[connects to Request Broker]
Required function params
Function:
WithdrawFunds(void *pEchoBackData,
char *pAcctId,
char *pUserId,
char *pBrokerId,
double dAmount,
char *pSegment,
char *pExchSeg,
char *pProduct);
Response Routine:
int GetWithdrawFundStart(void * pEchoBackData);
int GetWithdrawFund(char * pStatus,
char * pRemarks,
void * pEchoBackData);
int GetWithdrawFundEnd(void * pEchoBackData);
Field Description
pStatus Request Status
pRemarks Error message
Confidential [External] - Kambala Solutions Private Limited 10 of 18

Payin and Payout API v2.18.0
1.8.1. Code Snippet :
1 pNorenControl->WithdrawFunds(
2 (char*)"pEchoBackData",(char*)"SAM1",(char*)"SHRAMITH",
3 (char*)"KSPL",-100,(char*)"EQ",(char*)"NSE",(char*)"C");
1.9 WITHDRAW FUNDS2
[connects to Request Broker]
Required function params
Function:
WithdrawFunds2(void *pEchoBackData,
char *pAcctId,
long lTranRefNumber,
char *pUserId,
char *pBrokerId,
char *pBankName,
double dAmount,
char *pSegment,
char *pExchSeg,
char *pProduct);
Response Routine:
int GetWithdrawFund2Start(void *pEchoBackData);
int GetWithdrawFund2(char *pAccountId,
long lTranRefNumber,
double dAmount,
char *pTranStatus,
char *pRemarks,
void *pEchoBackData);
int GetWithdrawFund2End(void *pEchoBackData);
Field Description
Confidential [External] - Kambala Solutions Private Limited 11 of 18

Payin and Payout API v2.18.0
pStatus Request Status
pRemarks Error message
Code Snippet :
1 pNorenControl->WithdrawFunds2((char*)"pEchoBackData",
2 (char*)"JYOTHI", 10234567,(char*)"JYOTHI",(char*)"KSPL",
3 (char*)"HDFC",-100, nullptr,nullptr,nullptr);
Note:
lTranRefNumber -Transaction Reference Number is not mandatory field. If it is not
provided, our OMS will generate it internally. However, if client passes lTranRefNumber,
the same value will be used in the request.
1.10 CANCEL WITHDRAW FUNDS
[connects to Request Broker]
Functions:
int CancelWithdrawFunds(void *pEchoBackData,
char *pAcctId,
char *pUserId,
char *pBrokerId,
long lTranRefNumber); // All function params are mandatory
Response Routine:
int CancelWithdrawFundStart(void *pEchoBackData);
int CancelWithdrawFundsResponse(char *pAccountId,
long lTranRefNumber,
double dAmount,
int pTranStatus,
void *pEchoBackData);
int CancelWithdrawFundEnd(void *pEchoBackData);
Code Snippet :
1 pNorenControl->CancelWithdrawFunds(
Confidential [External] - Kambala Solutions Private Limited 12 of 18

Payin and Payout API v2.18.0
2 (char*)"pEchoBackData",(char*)"JYOTHI",(char*)"JYOTHI",
3 (char*)"KSPL",39457569678403);
1.11 PAYOUT STATUS VERIFY
[connects to Request Broker]
Functions:
int PayoutStatusVerify(void *pEchoBackData,
long lTranRefNumber); // All function params are mandatory
Response Routine:
int PayoutStatusStart(void *pEchoBackData);
int PayoutStatusResponse(void *pEchoBackData,
tsPayoutStatusRespParams *pPayinStatus);
int PayoutStatusEnd(void *pEchoBackData);
Code Snippet :
1 pNorenControl->PayoutStatusVerify(
2 (char*)"pEchoBackData",39457569678403);
1.12 GET WITHDRAW FUNDS REPORT
[connects to Request Broker]
Functions:
int GetWithdrawFundsReport(void *pEchoBackData,
char *pAcctId); // All function params are mandatory
Response Routine:
int GetWithdrawFundsReportStart(void *pEchoBackData);
int GetWithdrawFundsReportResp(tsFundsReportParams *pFundsReportParams,
void *pEchoBackData); //Transtatus
int GetWithdrawFundsReportEnd(void *pEchoBackData);
Code Snippet :
1 pNorenControl->GetWithdrawFundsReport(
Confidential [External] - Kambala Solutions Private Limited 13 of 18

Payin and Payout API v2.18.0
2 (char*)"pEchoBackData",(char*)"JYOTHI");
1.13 SUBSCRIBE PAYOUT UPDATE
[connects to Request Broker]
Function:
int PayOutUpdateSubscribe(void * pEchoBackData);
Response Routine:
int PayOutUpdate(char * pAccountId,
char * pSrcUserId,
char * pSrcBrokerId,
double dPayOut,
void * pEchoBackData);
1.14 UNSUBSCRIBE PAYOUT UPDATE
[connects to Request Broker]
Function:
int PayOutUpdateUnSubscribe(void * pEchoBackData);
Response Routine:
int PayOutUpdateUnSubscribeResponse(char * pStatus,
void * pEchoBackData); //pStatus Description
Confidential [External] - Kambala Solutions Private Limited 14 of 18

Payin and Payout API v2.18.0
2 Front-End Flow for Payout
2.1 Max Payout Amount display
● Field :Max Payout Amount
● This field displays the maximum eligible payout.
● The value is fetched using the GetWithdrawalAmt API.
2.2 Initiating Withdrawal
● UI PATH: Amount to Payout -> Proceed Button
● Action : When user clicks Proceed button, Payout request is initiated.
● The WithdrawFunds2 API is called with the required parameters.
Confidential [External] - Kambala Solutions Private Limited 15 of 18

Payin and Payout API v2.18.0
3 ANNEXURE
3.1 ADD FUNDS MANDATORY FIELDS
FIELD DESCRIPTION
pAcctId Investor User ID
lTranRefNumber Transaction Reference Number
pUserId Investor User ID
dAmount Amount in Rupees
pBrokerId Broker ID
3.2 WITHDRAW FUNDS2 MANDATORY FIELDS
FIELD DESCRIPTION MANDATORY
(Y/N)
pAcctId Investor User ID Y
pBrokerId Broker ID Y
pUserId Investor User ID Y
dAmount Amount in Rupees. Y
The dAmount will be negative value.
For example, if an investor has a fund of Rs
1000 and wants to payout Rs 700, the
dAmount field will be -700.
lTranRefNumber Transaction Reference Number N
Confidential [External] - Kambala Solutions Private Limited 16 of 18

Payin and Payout API v2.18.0
FIELD DESCRIPTION MANDATORY
(Y/N)
pBankName Bank Name N
pSegment Segment N
pExchSeg Exchange Segment N
pProduct Product N
3.3 TRANSACTION STATUS
STATUS POSSIBLE VALUES
Request Accepted 87
Failed 82
Canceled 88
BOD waiting 66
3.4 WITHDRAW FUNDS MANDATORY FIELDS
FIELD DESCRIPTION
pAcctId Investor User ID
pBrokerId Broker ID
pUserId Investor User ID
dAmount Amount in Rupees
3.5 UNSUBSCRIPTION FIELD DESCRIPTION
Confidential [External] - Kambala Solutions Private Limited 17 of 18

Payin and Payout API v2.18.0
Field Values
pStatus SUCCESS
FAILURE
Confidential [External] - Kambala Solutions Private Limited 18 of 18

