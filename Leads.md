#Leads
Lead information is obtained by the following methods

>####/client/{clientId}/leads/types
returns types of lead in the system with a count of how many there are of that type

```JSON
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
```

Where

**type** the type of lead  
**leads** the number of leads of this type  

>####/client/{clientId}/latestleads/{minutes}/{numberToGet}
This method gets the latest leads within the supplied number of miniutes. 
The **Max** allowed number of minutes is 60. The response will return a list of leads as follows

```JSON
[
    {
        "id": "00000000-0000-0000-0000-000000000000",
        "totalScore": 20,
        "type": "Lead",
        "status": "Open",
        "companyName": "Communigator Limited",
        "permaLink": "https://app.wowanalytics.co.uk/Permalink/Company/00000000-0000-0000-0000-000000000000",
        "assignedTo": [
                        {
                            "name": "A Sales",
                            "emailAddress": "a.sales@wowanalytics.co.uk"
                        }
                    ],
        "emailAddress": "auser@communigator.co.uk",
        "clientId": "00000000-0000-0000-0000-000000000000",
        "lastVisit": "2015-02-12T10:18:22",
        "leadBand": "Hot",
        "assignedDate": "2014-03-05T14:07:45",
        "firstVisit": "2014-11-12T15:17:09",
        "company": {
            "name": "Communigator Limited",
            "domain": "communigator.co.uk",
            "street": "The Old Byre, Peper Harow",
            "city": "Godalming",
            "county": "Surrey",
            "postCode": "GU2 8PR",
            "country": "United Kingdom",
            "region": "South East",
            "employees": "20 - 50",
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
            "phoneNumber": "+44 1483 698270",
            "companyDescription": "CommuniGator Ltd has a characteristically fresh approach; treat email marketing with the attention it deserves, and your audience will do the same. The features and functions of CommuniGator's digital marketing software (GatorMail) have been developed to make the marketers job easier and more effective. We work very closely with the Institute of Direct Marketing and the Direct Marketing Association to ensure our methods and practices are in line with best practice. Established in 2005, CommuniGator has rapidly become one of the leading email marketing software providers in the UK. Hundreds of companies rely on CommuniGator for on-demand, on-premise or fully managed email marketing solutions, including companies such as British Sugar, Visit Britain, Aspire Technology, La Manga Rentals and Jordans. \n\nWe will take into account your budget, listen to your objectives and requirements and advise on the right solution to deliver exactly what you need. Call us now on 01483 698270 to unleash the potential of email marketing for your business. ",
            "revenue": "$1M to $5M"
        }
    },
    {
        "id": "00000000-0000-0000-0000-000000000000",
        "totalScore": 100,
        "type": "Lead",
        "status": "Open",
        "companyName": "A Company",
        "permaLink": "https://app.wowanalytics.co.uk/Permalink/Company/00000000-0000-0000-0000-000000000000",
        "assignedTo": [],
        "emailAddress": "",
        "clientId": "00000000-0000-0000-0000-000000000000",
        "lastVisit": "2015-02-12T10:11:17",
        "leadBand": "Hot",
        "assignedDate": null,
        "firstVisit": "2014-11-12T15:13:25",
        "company": null
    }
]
```

**id** the id of the lead  
**totalScore** the total score of the lead  
**type** the type of lead  
**status** the lead status  
**companyName** the name of the company (will be "No Company" if the lead is a contact and is not associated with a company)  
**permaLink** the URL to the view the permalink for the lead  
**assignedTo** array of [[Models#User]] that the lead is assigned to
**emailAddress** the last email address picked up for the company  
**clientId** the client id that the lead belongs to (will be the same as the client id passed in)  
**lastVisit** the date and time of the last recorded visit
**leadBand** the lead band the lead is in based on the total score  
**assignedDate** the date and time that the lead was last assigned  
**firstVisit** the date and time of the leads first visit. For older leads this could be NULL  
**company** the [[Model#Company]] that the lead is for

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
