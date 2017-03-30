CreateResponseExport - success
   {
	u'meta': {
		u'httpStatus': u'200-OK',
		u'requestId': u'750c1b90-0a0d-407f-939f-cd220dbb112a'
	},
	u'result': {
		u'id': u'ES_f76o6ccltqp9qqnjeogdfpp9tr'
	}
   }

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

getSurvey

	<?xml version="1.0" encoding="UTF-8"?>
	<SurveyDefinition>
		<SurveyName>Biting Habits</SurveyName>
		<OwnerID>UR_2sExgmQSPbZHykt</OwnerID>
		<isActive>1</isActive>
		<CreationDate>2015-10-23 08:06:33</CreationDate>
		<LastModifiedDate>2015-10-23 09:03:33</LastModifiedDate>
		<StartDate>0000-00-00 00:00:00</StartDate>
		<ExpirationDate>0000-00-00 00:00:00</ExpirationDate>
		<Languages>
			<Language Default="1">EN</Language>
		</Languages>
		<Questions>
			<Question QuestionID="QID1">
				<Type>MC</Type>
				<Selector>SAVR</Selector>
				<SubSelector>TX</SubSelector>
				<QuestionText>
					<![CDATA[Did you bite a human inside of their house yestersday?]]>
				</QuestionText>
				<QuestionDescription>
					<![CDATA[Did you bite a human inside of their house yestersday?]]>
				</QuestionDescription>
				<ExportTag>
					<![CDATA[Q1]]>
				</ExportTag>
				<Validation>
					<ForceResponse>0</ForceResponse>
				</Validation>
				<Choices>
					<Choice ID="1" Recode="1">
						<Description>
							<![CDATA[Yes]]>
						</Description>
					</Choice>
					<Choice ID="2" Recode="2">
						<Description>
							<![CDATA[No]]>
						</Description>
					</Choice>
				</Choices>
			</Question>
			<Question QuestionID="QID2">
				<Type>MC</Type>
				<Selector>SAVR</Selector>
				<SubSelector>TX</SubSelector>
				<QuestionText>
					<![CDATA[Did you bite an animal yesterday?]]>
				</QuestionText>
				<QuestionDescription>
					<![CDATA[Did you bite an animal yesterday?]]>
				</QuestionDescription>
				<ExportTag>
					<![CDATA[Q2]]>
				</ExportTag>
				<Validation>
					<ForceResponse>0</ForceResponse>
				</Validation>
				<Choices>
					<Choice ID="1" Recode="1">
						<Description>
							<![CDATA[Yes]]>
						</Description>
					</Choice>
					<Choice ID="2" Recode="2">
						<Description>
							<![CDATA[No]]>
						</Description>
					</Choice>
				</Choices>
			</Question>
			<Question QuestionID="QID3">
				<Type>MC</Type>
				<Selector>SAVR</Selector>
				<SubSelector>TX</SubSelector>
				<QuestionText>
					<![CDATA[Did you bit a human outside of their house yesterday?]]>
				</QuestionText>
				<QuestionDescription>
					<![CDATA[Did you bit a human outside of their house yesterday?]]>
				</QuestionDescription>
				<ExportTag>
					<![CDATA[Q3]]>
				</ExportTag>
				<Validation>
					<ForceResponse>0</ForceResponse>
				</Validation>
				<Choices>
					<Choice ID="1" Recode="1">
						<Description>
							<![CDATA[Yes]]>
						</Description>
					</Choice>
					<Choice ID="2" Recode="2">
						<Description>
							<![CDATA[No]]>
						</Description>
					</Choice>
				</Choices>
			</Question>
		</Questions>
		<Blocks>
			<Block Description="Default Question Block" ID="BL_bjRmnCl7AUvhOfj">
				<BlockElements>
					<Question QuestionID="QID1"/>
					<Question QuestionID="QID2"/>
					<Question QuestionID="QID3"/>
				</BlockElements>
			</Block>
		</Blocks>
		<SurveyFlow>
			<Block FlowID="FL_2" ID="BL_bjRmnCl7AUvhOfj"/>
		</SurveyFlow>
		<EmbeddedData/>
	</SurveyDefinition>
