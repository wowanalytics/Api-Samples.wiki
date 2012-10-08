#API Methods

###Clients
The clients namespace handles information about clients that you have access too via the Api. The following methods are available

>####/clients
This method returns a list of clients that you have access too. The return will look like the following
		
		[
			{
			"id":"11F59D3C-7B42-4DA5-8E29-CB9A68DB204D",
			"name":"The Client Name A",
			"accountExpiry":"2013-02-26T00:00:00"
			},
			{
			"id":"11F59D3C-5B42-4DA5-8E29-CB9A68DB204D",
			"name":"The Client Name B",
			"accountExpiry":"2012-72-26T00:00:00"
			}
		]


>####/clients/{clientId}
This method returns the details about the selected client. The return will look like the following

		[
			{
			"id":"11F59D3C-7B42-4DA5-8E29-CB9A68DB204D",
			"name":"The Client Name A",
			"accountExpiry":"2012-08-26T00:00:00",
			"companyVisitsToday":6,
			"companyVisitsThisMonth":71
			}
		]

###Latest Leads
The latest leads namespace will return information about the latest leads

>####/LatestLeads/{clientId}/{minutes}/{numberToGet}
This method gets the latest leads within the supplied number of miniutes. The **Max** allowed number of minutes is 60. The response will be return a list of leads as follows

		[
			{
			"Id":"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
			"TotalScore":1388,
			"Type":"Customer",
			"Status":"Open",
			"CompanyName":"A Company",
			"EmailAddress":"",
			"PermaLink":"http://app.wowanalytics.co.uk/LeadDetails/Company?permalink=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
			"AssignedToName":"",
			"AssignedToEmail":"",
			"ClientId":"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
			},........
		]

Where

- Id = the id of the lead
- TotalScore = the total score of the lead over all time
- Type = the type of lead
- Status = the status of the lead
- CompanyName = the name of the company
- EmailAddress = the last email address that visited from the company
- PermaLink = a link the the company details
- AssignedToName = the name of the WOW user that is assigned the lead
- AssignedToEmail = the email address of the WOW user that is assigned the lead
- ClientId = the id of the client that the lead belongs to

If more than 60 minutes is requested you will get the following response

_HTTP/1.1 403 The max time for latest leads is 60 minutes_

###Leads
The leads namespace is used to obtain a list of leads. 

>####/Leads/{clientId}/
This method gets the all the company leads for the specified client in the system. The response will be return a list of leads as follows

		[
			{
			"Id":"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
			"TotalScore":1388,
			"Type":"Customer",
			"Status":"Open",
			"CompanyName":"A Company",
			"EmailAddress":"",
			"PermaLink":"http://app.wowanalytics.co.uk/LeadDetails/Company?permalink=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
			"AssignedToName":"",
			"AssignedToEmail":"",
			"ClientId":"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
			},........
		]

Where

- Id = the id of the lead
- TotalScore = the total score of the lead over all time
- Type = the type of lead
- Status = the status of the lead
- CompanyName = the name of the company
- EmailAddress = the last email address that visited from the company
- PermaLink = a link the the company details
- AssignedToName = the name of the WOW user that is assigned the lead
- AssignedToEmail = the email address of the WOW user that is assigned the lead
- ClientId = the id of the client that the lead belongs to

This data can be filtered and trimed using a subset of the OData standard. We currrently support the following

- $orderby
- $top
- $skip
- $filter