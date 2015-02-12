#API Methods

Below is the grouping of available api methods.

###Clients
The clients namespace handles information about clients that you have access to via the Api. The following methods are available

[[Clients]]


###Leads
Used to obtain lead information

[[Leads]]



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