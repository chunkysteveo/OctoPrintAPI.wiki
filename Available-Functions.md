OctoprintApi (Client &client, IPAddress octoPrintIp, int octoPrintPort, String apiKey);

OctoprintApi (Client &client, char* octoPrintUrl, int octoPrintPort, String apiKey);

sendGetToOctoprint(String command);

getOctoprintEndpointResults(String command);

getPrinterStatistics();

getOctoprintVersion();

getPrintJob();

sendPostToOctoPrint(String command, char* postData);

octoPrintConnectionDisconnect();

octoPrintConnectionAutoConnect();

octoPrintConnectionFakeAck();

octoPrintPrintHeadHome();

octoPrintGetPrinterSD();

octoPrintPrinterSDInit();

octoPrintPrinterSDRefresh();

octoPrintPrinterSDRelease();

octoPrintGetPrinterBed();

octoPrintJobStart();

octoPrintJobCancel();

octoPrintJobRestart();

octoPrintJobPauseResume();

octoPrintPrinterCommand(char* gcodeCommand);