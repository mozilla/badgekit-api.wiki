In this guide we will work through the steps required to retrieve badge data using BadgeKit API. If you have not yet installed the API, see the [wiki homepage](https://github.com/mozilla/badgekit-api/wiki) first.

In the below steps we will focus on the detail of retrieving badge data from the API - for a more general introduction to using the API, including an overview of supporting technologies, resources and concepts, see [Using BadgeKit API](https://github.com/mozilla/badgekit-api/wiki/Using-BadgeKit-API).

## API Requests

BadgeKit API provides various endpoints for retrieving badge data. You can fetch the data for all badges in a System, Issuer or Program (if you are using these admin levels, otherwise you can simply fetch badges from your default System). You can also retrieve data for a particular badge and can filter the results to include (or not) archived badges.

As with all of the API calls, your requests must be authenticated.

### Retrieving all badges within a System

You can retrieve all badges within a System using the following path:

```
/systems/system-slug/badges
```

The `system-slug` should be the slug for your System. 

__Every instance of BadgeKit API needs at least one entry in the`systems` table in order to function - if you are not using the additional admin levels, your requests need only be preceded by the name of your default system.__

The following code excerpt demonstrates how this might look in a node.js app, including authentication. In this example the System is named `badgekit`, the location of the BadgeKit API is `yourapilocation.com` and the API secret is `yoursecret`:

```
var jws = require('jws');

//...

var claimData = {
	header: {typ: 'JWT', alg: 'HS256'},
		payload: {
			key: 'master',
			exp: Date.now() + (1000 * 60),
			method: 'GET',
			path: '/systems/badgekit/badges'
	},
	secret: 'yoursecret'
};

var requestOptions = {
	host : 'yourapilocation.com',
	path : '/systems/badgekit/badges', 
	method : 'GET', 
	headers: { 'Authorization': 'JWT token="' + jws.sign(claimData) + '"' }
};
```

Below we look at the [response structure](#json-response).

### Retrieving badges within an Issuer

In BadgeKit admin, a System can include multiple Issuers. To retrieve the badges within an Issuer, the API provides the following endpoint:

```
/systems/system-slug/issuers/issuer-slug/badges
```

Again, the system and issuer slug values should match what's in your BadgeKit API database.

Here is a corresponding node.js example:

```
var jws = require('jws');

//...

var claimData = {
	header: {typ: 'JWT', alg: 'HS256'},
		payload: {
			key: 'master',
			exp: Date.now() + (1000 * 60),
			method: 'GET',
			path: '/systems/badgekit/issuers/newtown-library/badges'
	},
	secret: 'yoursecret'
};

var requestOptions = {
	host : 'yourapilocation.com',
	path : '/systems/badgekit/issuers/newtown-library/badges', 
	method : 'GET', 
	headers: { 'Authorization': 'JWT token="' + jws.sign(claimData) + '"' }
};
```

In this case the Issuer slug is `newtown-library`.

### Retrieving badges within a Program

In BadgeKit admin, a System can have multiple Issuers and an Issuer can have multiple Programs. To retrieve the badges for a particular Program, the API provides the following endpoint:

```
/systems/system-slug/issuers/issuer-slug/programs/program-slug/badges
```

The System, Issuer and Program slug values should match the entries in your BadgeKit API database.

The corresponding node.js example for this endpoint would be as follows:

```
var jws = require('jws');

//...

var claimData = {
	header: {typ: 'JWT', alg: 'HS256'},
		payload: {
			key: 'master',
			exp: Date.now() + (1000 * 60),
			method: 'GET',
			path: '/systems/badgekit/issuers/newtown-library/programs/great-readers/badges'
	},
	secret: 'yoursecret'
};

var requestOptions = {
	host : 'yourapilocation.com',
	path : '/systems/badgekit/issuers/newtown-library/programs/great-readers/badges', 
	method : 'GET', 
	headers: { 'Authorization': 'JWT token="' + jws.sign(claimData) + '"' }
};
```

In this case the Program slug is `great-readers`.

### Retrieving a particular badge

You can use BadgeKit API to retrieve the data for a specific badge using the following endpoint, which includes the badge slug:

```
/systems/system-slug/badges/badge-slug
```

For a specific badge within an Issuer and/or Program, the path would be adjusted as follows:

```
/systems/system-slug/issuers/issuer-slug/badges/badge-slug
/systems/system-slug/issuers/issuer-slug/programs/program-slug/badges/badge-slug
```

In a node.js app, this request may appear as follows:

```
var jws = require('jws');

//...

var claimData = {
	header: {typ: 'JWT', alg: 'HS256'},
		payload: {
			key: 'master',
			exp: Date.now() + (1000 * 60),
			method: 'GET',
			path: '/systems/badgekit/badges/fiction-reader'
	},
	secret: 'yoursecret'
};

var requestOptions = {
	host : 'yourapilocation.com',
	path : '/systems/badgekit/badges/fiction-reader', 
	method : 'GET', 
	headers: { 'Authorization': 'JWT token="' + jws.sign(claimData) + '"' }
};
```

In this case the badge slug is `fiction-reader`.

### Filtering for archived badges

You can optionally supply an `archived` parameter to the badge retrieval requests (for endpoints returning multiple badges) - filtering to include/ not include archived badges:

```
//return only archived
/systems/system-slug/badges?archived=true

//return only unarchived
/systems/system-slug/badges?archived=false

//return all regardless of archived status
/systems/system-slug/badges?archived=any
```

_You will of course need to alter your path for Issuer and Program badges if necessary._

## JSON Response

The method you use to make the request will depend on your own site. The following excerpt of a node app demonstrates:

```
var http = require("http");
//...

var apiRequest = http.request(requestOptions, function(apiResult) {
 
	apiResult.on('data', function(badgeData) {
		process.stdout.write(badgeData);
	});
 
});
```

This excerpt merely writes the data to standard output, but you can parse the JSON using a method of your choice, for example with `JSON.parse(badgeData)` in JavaScript.

BadgeKit API returns JSON data to your requests. The following example demonstrates a list of badges returned for a System:

```
{
	"badges": 
	[
		{
			"id": 31,
			"slug": "coffeelandia-assistant-store-manager",
			"name": "Coffeelandia Assistant Store Manager",
			"strapline": "Achieved level of Assistant Store Manager, can perform various store tasks. Leadership, financial expertise, and dynamic problem solving.",
			"earnerDescription": "Earning the Coffeelandia Assistant Store Manager represents significant commitment to the Coffelandia ethos. We believe in fair trade, fair work and fair play: our Assistant Managers represent those values and more. When you earn this badge, you earn a permanent and special place in our Coffelandia family.",
			"consumerDescription": "At Coffelandia, we believe in fair trade, fair work and fair play:  our Assistant Managers represent those high values and more. Earning the Coffeelandia  Assistant Store Manager represents an awesome commitment to the Coffelandia ethos and completion of our rigorous assistant manager training. These badge earners have not only  performed all of the roles and duties of all team members, they have also exhibited superior communication skills, dynamic customer service, and perhaps most importantly, they have repeatedly demonstrated a deep and abiding love for coffee and the people who drink it. We only wish that you could smell this badge because it would smell like Coffelandia love.",
			"issuerUrl": "www.coffeeland.ia",
			"rubricUrl": "",
			"timeValue": 0,
			"timeUnits": "minutes",
			"limit": 0,
			"unique": 0,
			"created": "2014-04-25T10:10:53.000Z",
			"imageUrl": "http://yourbadgekitappsite.com/images/badge/51",
			"archived": false,
			"system": 
			{
				"id": 1,
				"slug": "badgekit",
				"url": "http://yourbadgekitappsite.com",
				"name": "Lovely System",
				"email": null,
				"imageUrl": null
			},

			"criteriaUrl": "http://yourbadgekitappsite.com/badge/coffeelandia-assistant-store-manager/criteria",
			"criteria": 
			[
				{
					"description": "Performs all roles and duties of a Team Member. ",
					"required": 1,
					"note": ""
				},

				{
					"description": "Models, upholds, and communicates existing and new policies, practices, and standards. ",
					"required": 1,
					"note": ""
				},

				{
					"description": "Assists in development of and execution of local sales building and national marketing programs. ",
					"required": 1,
					"note": ""
				}
			]
		},

		{
			"id": 51,
			"slug": "civics-participation",
			"name": "Civics Participation",
			"strapline": "Successful completion of English instruction and other skills for state citizenship. Validation of work toward applying for US citizenship.",
			"earnerDescription": "As a State Civics Participation badge earner you indicate to the world your commitment to becoming a participating member of the state. This badge also contributes toward the completion of the requirements for US citizenship. ",
			"consumerDescription": "The State Civics Participation  demonstrates successful completion of English instruction and other required skills for state citizenship. It indicates completion of high school or  high school training equivalency. The Civic participation badge indicates the earner has plans to continue their education at a variety of levels at Technical College. This badge acts as validation of work toward applying for US citizenship.",
			"issuerUrl": "statecivics.com",
			"rubricUrl": "",
			"timeValue": 0,
			"timeUnits": "minutes",
			"limit": 0,
			"unique": 0,
			"created": "2014-04-25T10:22:42.000Z",
			"imageUrl": "http://yourbadgekitappsite.com/images/badge/21",
			"archived": false,
			"system": 
			{
				"id": 1,
				"slug": "badgekit",
				"url": "http://yourbadgekitappsite.com",
				"name": "Lovely System",
				"email": null,
				"imageUrl": null
			},

			"criteriaUrl": "http://yourbadgekitappsite.com/badge/civics-participation/criteria",
			"criteria": 
			[
				{
					"description": "    The State Civics Participation badge demonstrates the earner has met state requirements for English instruction and additional skills for state citizenship. The earner has taken classes in English instruction as well as additional training in job readiness. It indicates completion of high school or high school training equivalency. The Civic participation badge is one step in the pathway to continued education at a variety of levels at Technical College. This badge can act as validation of work completed toward applying for US citizenship.",
					"required": 0,
					"note": ""
				}
			]
		},

		{
			"id": 61,
			"slug": "dowell-and-co-group-leader",
			"name": "DoWell and Co Group Leader",
			"strapline": "The Group Leader badge acknowledges dynamic, effective leadership amongst peers in the realm of program facilitation.",
			"earnerDescription": "The Group Leader badge communicates that you are a leader amongst your peers. With it you demonstrate that you have effectively performed at least four of the following skills at DoWell and Co - communication, delegation, organization, responsibility & ownership, and passionate commitment.",
			"consumerDescription": "The DoWell & Co Group Leadership badge communicates important leadership values that we hold dear at DoWell & Co. Values that will serve an earner throughout their life. This badge represents breadth and depth of commitment to at least four of the five necessary leadership skills: communication, delegation,  organization, responsibility & ownership, and passionate commitment. Along with the other DoWell & Co badges, particularly Group Management and Time Management, the earning of this badge acknowledges exemplary achievement of the highest sort at DoWell & Co for groups of 7-12 members.",
			"issuerUrl": "dowellandco.co",
			"rubricUrl": "",
			"timeValue": 0,
			"timeUnits": "minutes",
			"limit": 0,
			"unique": 0,
			"created": "2014-04-25T14:04:48.000Z",
			"imageUrl": "http://yourbadgekitappsite.com/images/badge/91",
			"archived": false,
			"system": 
			{
				"id": 1,
				"slug": "badgekit",
				"url": "http://yourbadgekitappsite.com",
				"name": "Lovely System",
				"email": null,
				"imageUrl": null
			},

			"criteriaUrl": "http://yourbadgekitappsite.com/badge/dowell-and-co-group-leader/criteria",
			"criteria": 
			[
				{
					"description": "The Group Leader badge recognizes achievement in the realm of program facilitation. It acknowledges dynamic, effective interaction with peers in the completion of a group project. Group Leaders possess some form of at least four of the following five skills:\r\n\r\n-superior communication skills\r\n-effective delegation skills\r\n-advanced organization skills\r\n-personal responsibility & ownership skills\r\n-passionate commitment",
					"required": 1,
					"note": ""
				},

				{
					"description": "This badge illustrates expertise in reaching goals involving complex collaborative environments of groups ranging in size between 7 and 12 members.",
					"required": 0,
					"note": ""
				}
			]
		}
	]
}
```

If you're using the BadgeKit Web app to create and publish badges, some of the URLs in the data will point to the location you're hosting it at (or badgekit.org if you're using the Mozilla-hosted version).

For more about badge metadata, see the current [assertion specification](https://github.com/mozilla/openbadges-specification/blob/master/Assertion/latest.md).

__This guide will be expanded really soon to include examples of processing the returned JSON data/ looping through a badge list to parse/ present data for individual badges within HTML.__