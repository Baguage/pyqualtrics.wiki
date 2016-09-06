sendSurveyToPanel, sendSurveyToIndividual - success

    {
      "Meta":{"Status":"Success","Debug":""},
      "Result": {"Success":true,"EmailDistributionID":"EMD_0DQNoLbdDMeGvK5","DistributionQueueID":"EMD_0DQNoLbdDMeGvK5"}
    }

getPanel - success

	[{
		"RecipientID": "MLRP_7OPhUKyNICMBG4Z",
		"FirstName": "Alex",
		"LastName": "Vyushkov",
		"Email": "email@example.com",
		"ExternalDataReference": null,
		"Unsubscribed": "0",
		"EmbeddedData": []
	}]

getLegacyResponseData - success

	{
		"R_2sPsOsGV0GSrLJb": {
			"ResponseSet": "Default Response Set",
			"Name": "Anonymous",
			"ExternalDataReference": "",
			"EmailAddress": "",
			"IPAddress": "129.74.117.12",
			"Status": "4",
			"StartDate": "2016-04-08 12:04:00",
			"EndDate": "2016-04-08 12:04:00",
			"Finished": "1",
			"SubjectID": "PY0001",
			"Q1": 1,
			"Q2": 3
		}
	}

getLegacyResponseData - success, ResponsesInProgress=1

	{
		"FS_3HApVtDntAamHDi": {
			"ResponseSet": "",
			"Name": "Anonymous",
			"ExternalDataReference": "",
			"EmailAddress": "",
			"IPAddress": "98.220.1.194",
			"Status": 0,
			"StartDate": "2016-06-11 00:17:02",
			"EndDate": "2016-06-11 06:17:02",
			"Finished": 0,
			"SubjectID": "",
			"Q1": 1,
			"Q2": ""
		}
	}

getLegacyResponseData - error, Missing or Invalid LastResponseID

	{
		"Meta": {
			"Status": "Error",
			"RequestType": "getLegacyResponseData",
			"ErrorCode": 400,
			"QualtricsErrorCode": "ESRV35|LastResponseID",
			"ErrorMessage": "Invalid request. Missing or invalid parameter LastResponseID.",
			"Debug": ""
		},
		"Result": null
	}