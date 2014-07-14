#API Methods

###Clients
The clients namespace handles information about clients that you have access to via the Api. The following methods are available

>####/clients
This method returns a list of clients that you have access to. The return will look like the following
see 


		[
			{
				"id": "157a7a31-464b-4ec8-a48d-dd16c3e72ce6",
				"name": "sample string 2",
				"accountExpiry": "2014-02-24T13:23:07.3607675+00:00",
				"trackingCode": "sample string 3",
				"domains": [
					"sample string 1",
					"sample string 2"
				]
			},
			{
			"id": "157a7a31-464b-4ec8-a48d-dd16c3e72ce6",
			"name": "sample string 2",
			"accountExpiry": "2014-02-24T13:23:07.3607675+00:00",
			"trackingCode": "sample string 3",
			"domains": [
				"sample string 1",
				"sample string 2"
				]
			}
		]


**id** the client id  
**name** the client name  
**accountExpiry** the date that the account expires  
**trackingCode** the tracking code that needs to be on the clients site to track  
**domains** list of the domains that are vaid for tracking


>####/client/{clientId}
This method returns details about the selected client. The return will look like the following

		{
			"id":"11F59D3C-7B42-4DA5-8E29-CB9A68DB204D",
			"name":"The Client Name A",
			"accountExpiry":"2012-08-26T00:00:00",
			"companyVisitsToday":6,
			"companyVisitsThisMonth":71
			"trackingCode": "sample string 3",
			"domains": [
				"sample string 1",
				"sample string 2"
				]
		}

**id** the client id  
**name** the client name  
**accountExpiry** the date that the account expires  
**companyVisitsToday** the number of company visits to the client website today  
**companyVisitsThisMonth** the number of company visits to the client website this month  
**trackingCode** the tracking code that needs to be on the clients site to track  
**domains** list of the domains that are vaid for tracking  

###Leads
Lead informaion is obtained by the following methods

>####/client/{clientId}/latestleads/{minutes}/{numberToGet}
This method gets the latest leads within the supplied number of miniutes. 
The **Max** allowed number of minutes is 60. The response will return a list of leads as follows

		[
			{
				"id": "bf4d7633-3384-424f-9981-77abcdd24c17",
				"totalScore": 2,
				"type": "sample string 3",
				"status": "sample string 4",
				"companyName": "sample string 5",
				"permaLink": "sample string 6",
				"assignedTo": {
					"name": "sample string 1",
					"emailAddress": "sample string 2"
					},
				"emailAddress": "sample string 7",
				"clientId": "sample string 8",
				"lastVisit": "2014-02-24T14:04:56.2124863+00:00",
				"leadBand": "sample string 9",
				"assignedDate": "2014-02-24T14:04:56.2134868+00:00",
				"firstVisit": "2014-02-24T14:04:56.2134868+00:00"
				},
			{
				"id": "bf4d7633-3384-424f-9981-77abcdd24c17",
				"totalScore": 2,
				"type": "sample string 3",
				"status": "sample string 4",
				"companyName": "sample string 5",
				"permaLink": "sample string 6",
				"assignedTo": {},
				"emailAddress": "sample string 7",
				"clientId": "sample string 8",
				"lastVisit": "2014-02-24T14:04:56.2124863+00:00",
				"leadBand": "sample string 9",
				"assignedDate": "2014-02-24T14:04:56.2134868+00:00",
				"firstVisit": "2014-02-24T14:04:56.2134868+00:00"
			}
		]

Where

**id** the id of the lead  
**totalScore** the total score of the lead over all time  
**type** the type of lead  
**status** the status of the lead  
**companyName** the name of the company `(will be "No Company" if the lead is a contact and is not associated with a company)`  
**permaLink** the permalink to the lead.   
**assignedTo** who the lead has been assigned to  
**emailAddress** the last email address of the contact visiting for the company if the type is not a Contact.   
If the type is a contact, this is the email address of the contact  
**clientId** the client id that the lead belongs to  
**lastVisit** the date and time of the last visit  
**leadBand** the lead band that the lead is in  
**assignedDate** the date that the lead was assigned `null if not assigned`  
**firstVisit** the date that the lead first visited `Note: this can be null`  

If more than 60 minutes is requested you will get the following response, along with a 403 forbidden error if using HttpRequest

_HTTP/1.1 403 The max time for latest leads is 60 minutes_

>####/client/{clientId}/leads/{type}/{startDate}/{endDate}/{page}/{take}
This method gets the leads from the specified date range, for the requested lead type
**{type}** the type of lead to return  
**{startDate}** the date to get the leads from (in the format yyyy-mm-dd)  
**{endDate}** the date to get the leads too (in the format of yyyy-mm-dd)  
**{page}** the page to get  
**{take}** the number of leads to get per page

		{
			"data": [
				{
					"id": "bf4d7633-3384-424f-9981-77abcdd24c17",
					"totalScore": 2,
					"type": "sample string 3",
					"status": "sample string 4",
					"companyName": "sample string 5",
					"permaLink": "sample string 6",
					"assignedTo": {
						"name": "sample string 1",
						"emailAddress": "sample string 2"
						},
					"emailAddress": "sample string 7",
					"clientId": "sample string 8",
					"lastVisit": "2014-02-24T14:04:56.2124863+00:00",
					"leadBand": "sample string 9",
					"assignedDate": "2014-02-24T14:04:56.2134868+00:00",
					"firstVisit": "2014-02-24T14:04:56.2134868+00:00"
					},
				{
					"id": "bf4d7633-3384-424f-9981-77abcdd24c17",
					"totalScore": 2,
					"type": "sample string 3",
					"status": "sample string 4",
					"companyName": "sample string 5",
					"permaLink": "sample string 6",
					"assignedTo": {},
					"emailAddress": "sample string 7",
					"clientId": "sample string 8",
					"lastVisit": "2014-02-24T14:04:56.2124863+00:00",
					"leadBand": "sample string 9",
					"assignedDate": "2014-02-24T14:04:56.2134868+00:00",
					"firstVisit": "2014-02-24T14:04:56.2134868+00:00"
				}
			],
			"pageCount": 7,
			"totalItemCount": 70,
			"pageIndex": 0,
			"pageNumber": 1,
			"pageSize": 10,
			"hasPreviousPage": false,
			"hasNextPage": false,
			"isFirstPage": true,
			"isLastPage": false,
			"firstItemOnPage": 1,
			"lastItemOnPage": 10
		}


Where

**data** is an array of leads  
	**id** the id of the lead  
	**totalScore** the total score of the lead over all time  
	**type** the type of lead  
	**status** the status of the lead  
	**companyName** the name of the company `(will be "No Company" if the lead is a contact and is not associated with a company)`  
	**permaLink** the permalink to the lead.   
	**assignedTo** who the lead has been assigned to  
	**emailAddress** the last email address of the contact visiting for the company if the type is not a Contact.   
	If the type is a contact, this is the email address of the contact  
	**clientId** the client id that the lead belongs to  
	**lastVisit** the date and time of the last visit  
	**leadBand** the lead band that the lead is in  
	**assignedDate** the date that the lead was assigned  
	**firstVisit** the date that the lead first visited  
**pageCount** the number of pages available  
**totalItemCount** the total number of leads found  
**pageIndex** the index of the current page `(zero based)`  
**pageNumber** the number of the current page  
**pageSize** how many leads are contained on the current page  
**hadPreviousPage** is a previous page available  
**hasNextPage** is there another page to request  
**isFirstPage** is this the first page in the available results  
**isLastPage** is this the past page in the available results  
**firstItemOnPage** the index of the first item on the page in relation to the complete resultset `(one based)`  
**lastItemOnPage** the index of the last item on the page in relation to the complete resultset `(one based)`  

>####/client/{clientId}/lead/{leadId}
returns the requested lead id

		{
			"id": "bf4d7633-3384-424f-9981-77abcdd24c17",
			"totalScore": 2,
			"type": "sample string 3",
			"status": "sample string 4",
			"companyName": "sample string 5",
			"permaLink": "sample string 6",
			"assignedTo": {
				"name": "sample string 1",
				"emailAddress": "sample string 2"
				},
			"emailAddress": "sample string 7",
			"clientId": "sample string 8",
			"lastVisit": "2014-02-24T14:04:56.2124863+00:00",
			"leadBand": "sample string 9",
			"assignedDate": "2014-02-24T14:04:56.2134868+00:00",
			"firstVisit": "2014-02-24T14:04:56.2134868+00:00"
		}


Where

**id** the id of the lead  
**totalScore** the total score of the lead over all time  
**type** the type of lead  
**status** the status of the lead  
**companyName** the name of the company `(will be "No Company" if the lead is a contact and is not associated with a company)`  
**permaLink** the permalink to the lead.   
**assignedTo** who the lead has been assigned to  
**emailAddress** the last email address of the contact visiting for the company if the type is not a Contact.   
If the type is a contact, this is the email address of the contact  
**clientId** the client id that the lead belongs to  
**lastVisit** the date and time of the last visit  
**leadBand** the lead band that the lead is in  
**assignedDate** the date that the lead was assigned `null if not assigned`  
**firstVisit** the date that the lead first visited `Note: this can be null`  

>####/client/{clientId}/lead/types
returns types of lead in the system with a count of how many there are of that type

		[
			{
				"type": "Contact",
				"leads": 287
			},
			{
				"type": "Customer",
				"leads": 84
			},
			{
				"type": "Lead",
				"leads": 1792
			},
			{
				"type": "Partner",
				"leads": 1
			},
			{
				"type": "Qualified",
				"leads": 13
			},
			{
				"type": "Self",
				"leads": 1
			},
			{
				"type": "Supplier",
				"leads": 2
			}
		]


Where

**type** the type of lead  
**leads** the number of leads of this type  

>####/client/{clientId}/lead/types/{startDate}/{endDate}
returns types of lead in the system with a count of how many there are of that type
**{startDate}** the date to get the leads from (in the format yyyy-mm-dd)  
**{endDate}** the date to get the leads too (in the format of yyyy-mm-dd)  

		[
			{
				"type": "Contact",
				"leads": 287
			},
			{
				"type": "Customer",
				"leads": 84
			},
			{
				"type": "Lead",
				"leads": 1792
			},
			{
				"type": "Partner",
				"leads": 1
			},
			{
				"type": "Qualified",
				"leads": 13
			},
			{
				"type": "Self",
				"leads": 1
			},
			{
				"type": "Supplier",
				"leads": 2
			}
		]


Where

**type** the type of lead  
**leads** the number of leads of this type  

###Company
Company informaion is obtained by the following methods

>####/client/{clientId}/company/{leadId}
returns the requested company information for the lead

    {
        "name": "Communigator Limited",
        "domain": "communigator.co.uk",
        "city": "Guildford",
        "county": "Surrey",
        "postCode": "GU2 8XP",
        "country": "United Kingdom",
        "employees": "35",
        "industries": [
            {
                "name": "Advertising & Marketing",
                "level1": "Bizservice",
                "level2": "Marketing",
                "level3": null
            },
            {
                "name": "Business Services",
                "level1": "Bizservice",
                "level2": null,
                "level3": null
            },
            {
                "name": "Custom Software & Technical Consulting",
                "level1": "Software",
                "level2": "Consulting",
                "level3": null
            },
            {
                "name": "Software",
                "level1": "Software",
                "level2": null,
                "level3": null
            }
        ],
        "phoneNumber": null,
        "companyDescription": "CommuniGator Ltd has a characteristically fresh approach; treat email marketing with the attention it deserves, and your audience will do the same. The features and functions of CommuniGator's digital marketing software (GatorMail) have been developed to make the marketers job easier and more effective. We work very closely with the Institute of Direct Marketing and the Direct Marketing Association to ensure our methods and practices are in line with best practice. Established in 2005, CommuniGator has rapidly become one of the leading email marketing software providers in the UK. Hundreds of companies rely on CommuniGator for on-demand, on-premise or fully managed email marketing solutions, including companies such as British Sugar, Visit Britain, Aspire Technology, La Manga Rentals and Jordans. \n\nWe will take into account your budget, listen to your objectives and requirements and advise on the right solution to deliver exactly what you need. Call us now on 01483 698270 to unleash the potential of email marketing for your business. "
    }


Where
**name** is the company name  
**domain** the domain for the company (if known)  
**city** the city the company is based in (if known)  
**county** the county the company is base in (if known)  
**postcode** the postcode for the company (if known)  
**employees** the employee band range (if known)  
**industries** the industrys that the company belongs to (if known)  
**region** the region of the company (if known)  
**phoneNumber** the companies phone number (if known)  
**companyDescription** descripton for the company

>####/client/{clientId}/trackedlinks/{take}
returns the tracked links captured in the system. **NOTE: This needs to be enabled, please contact sales**

		{
			"processId": "5cb66868-771e-49b2-9123-a8390ef7a582",
			"trackedLinks": [
				{
					"linkId": "5b3fc1e3-4783-44e2-9f10-f5e659e58065",
					"title": "sample string 1",
					"url": "sample string 2",
					"categories": [
					"sample string 1",
					"sample string 2"
					],
					"visited": "2014-02-24T15:58:05.8361446+00:00",
					"pageType": "sample string 4",
					"leadId": "7251e054-ff7f-468d-b8d3-d0b99654affd",
					"refererUrl": "sample string 5",
					"webBrowser": "sample string 6",
					"campaign": "sample string 7",
					"pageScore": 8,
					"source": "sample string 9",
					"medium": "sample string 10",
					"term": "sample string 11",
					"contactId": "329e4961-bd31-45fe-88a5-ab8698bbc824",
					"crmPersonId": "sample string 12",
					"crmType": "sample string 13",
					"crmAccountId": "sample string 14",
					"emailAddress": "sample string 15"
				},
				{
					"linkId": "5b3fc1e3-4783-44e2-9f10-f5e659e58025",
					"title": "sample string 1",
					"url": "sample string 2",
					"categories": [
						"sample string 1",
						"sample string 2"
					],
					"visited": "2014-02-24T15:58:05.8361446+00:00",
					"pageType": "sample string 4",
					"leadId": "7251e054-ff7f-468d-b8d3-d0b99654affd",
					"refererUrl": "sample string 5",
					"webBrowser": "sample string 6",
					"campaign": "sample string 7",
					"pageScore": 8,
					"source": "sample string 9",
					"medium": "sample string 10",
					"term": "sample string 11",
					"contactId": "329e4961-bd31-45fe-88a5-ab8698bbc824",
					"crmPersonId": "sample string 12",
					"crmType": "sample string 13",
					"crmAccountId": "sample string 14",
					"emailAddress": "sample string 15"
				}
			]
		}


Where
**processId** the id of this call. Required for the  [markprocessed call](#wiki-clientclientidtrackedlinksmarkprocessedprocessid)
**trackedLinks** array of tracked links recorded  
	**linkId** unique identifier for the tracked link
	**title** is the page title  
	**url** is the page url  
	**categories** is an array of categories that the page is assigned to within WOW  
	**visited** is the datetime that the page was visited  
	**pageType** is the type of page  
	**leadId** is the Id of the Company Lead that visited  
	**refererUrl** is the referer url for the page  
	**webBrowser** is the web browser used to view the page  
	**campaign** is the campagin last used to visit the page  
	**pageScore** is the score the page is assigned within WOW  
	**source** is the utm_source for the page view  
	**medium** is the utm_medium for the page view  
	**term** is the utm_term for the page view  
	**contactId** is the id of the Contact Lead that visited  
	**crmPersonId** only valid if using Communigator intergration  
	**crmAccountId** only valid if using Communigator intergration  
	**emailAddress** the email address of the contact


>####/client/{clientId}/trackedlinks/markprocessed/{processId}
marks the tracked links as processed so that they will not be returned again

###Settings
Methods for obtaining system settings

>####/settings/leadtypes
returns a list of available lead types as an array of strings