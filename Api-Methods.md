#API Methods

###Clients
The clients namespace handles information about clients that you have access too via the Api. The following methods are available

>####/clients/available
This method returns a list of clients that you have access too. The return will look like the following
	
	{"Data":
		[
			{
			"Id":"11F59D3C-7B42-4DA5-8E29-CB9A68DB204D",
			"Name":"The Client Name A"
			},
			{
			"Id":"11F59D3C-5B42-4DA5-8E29-CB9A68DB204D",
			"Name":"The Client Name B"
			}
		]
	,"Error":null}

The *Data* type is a list of clients containing the client id and the client name.

>####/clients/detail/{Client Id}
This method returns the details about the selected client. The return will look like the following

	{"Data":
		{
		"Id":"11F59D3C-7B42-4DA5-8E29-CB9A68DB204D",
		"Name":"The Client Name A",
		"AccountExpiry":"2012-08-26T00:00:00",
		"CompanyVisitsToday":6,
		"CompanyVisitsThisMonth":71
		},
	"Error":null}

###Leads
The leads namespace handlies information about leads.

>####/leads/latest/{clientId}/{minutes}/{numberToGet}
This method gets the latest leads within the supplied number of miniutes. The **Max** allowed number of minutes is 60. The response will be return a list of leads as follows

	{"Data":
		[
			{"Id":"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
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
		],
	"Error":null}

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

	{
	"Data":null,
	"Error":
		{
		"Description":"The max time for latest leads is 60 minutes",
		"ErrorCode":1000,"StatusCode":403
		}
	}