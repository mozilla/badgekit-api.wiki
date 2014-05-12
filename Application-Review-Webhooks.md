This guide will demonstrate how you can configure a webhook to receive notification of badge application reviews being submitted via BadgeKit API. If you haven't seen it already, you may want to check out the guide to [Submitting Applications](https://github.com/mozilla/badgekit-api/wiki/Submitting-Applications) first. We will add our webhook URL to the BadgeKit database so that it receives notification of badging events. After that we will process the data BadgeKit API sends when an application review is submitted, building the data into an email to send to the badge earner.

__The initial API guides will use node.js examples to demonstrate the key processes you need to connect BadgeKit to your own earner-facing site. Over time we will add to the guides with examples for other languages/ platforms.__

## Application Reviews

You can allow people to earn the badges you publish via BadgeKit in various ways, one of which involves applications. With this approach, as an issuer, you can list available badges on your site, allowing potential earners to submit applications, supplying supporting evidence. If you're using the BadgeKit Web app, submitted applications will appear in the _Applications > Pending_ section. 

When a reviewer assesses a pending application and submits their review, your site can receive notification of this event. This allows you to communicate with the earner, informing them whether or not their application was successful and optionally forwarding feedback from the reviewer. You can deliver information via your site or via email to meet the requirements of your own community.

__Note that when an application is reviewed as meeting the criteria for a badge, in which case the application status is `approved`, this does not mean that the badge is automatically issued to the earner.__ Instead, your site must create a badge instance following a successful review - optionally after offering the badge to the earner and awaiting their confirmation. This allows you to manage cases where permissions may be required for younger earners. When you do use the API endpoints to create the badge instance, you can receive another notification at your webhook URL. At this point you can follow up with the earner, for example offering them the opportunity to push their new badge to a backpack.

The following represents a typical flow for this process:

* Earner applies for a badge.
* Reviewer assesses badge application.
* Webhook receives application review submitted notification.
* Webhook communicates with earner, informing them of the review.
* If the application was approved, the earner is offered the badge.
* If the earner chooses to accept the badge, issuer site creates a badge instance.
* Webhook receives badge issued notification.
* Issuer site follows up with earner, e.g. offering to push badge to backpack.

In this guide we will demonstrate the following parts of this process: configuring a webhook in the API database; receiving the application review notification in the webhook; processing the application review data and including it in an email to the earner.

Even if you do not plan on using the process as it is outlined above, the code examples below will demonstrate how to receive and process the application review webhook data. You can see a more complete working example of this process in the [Open Badges - Badges](https://github.com/mozilla/openbadges-badges/blob/master/app/lib/openbadger-hooks.js) code.

## Configuring a Webhook

Your BadgeKit API instance database contains a `webhooks` table. To receive notification of badging events, insert a record in the table, including the URL at which you are going to process the received data, a secret you will use to decode the data and the ID for the system your webhook is going to be associated with. The following sample SQL demonstrates:

```sql
INSERT INTO 'webhooks' ('id', 'url', 'secret', 'systemId') VALUES (null, 'http://issuersite.com/hook', 'asecret', 1);
```

## Verifying the Data

At the URL you specified in your webhook table, you can process the data sent from the API when an application is reviewed. To demonstrate the process in a node.js app, we will use the following resources:

```js
var jws = require('jws');
var bodyParser = require('body-parser');
app.use(bodyParser.json());
var crypto = require("crypto");
```

You will need these installed (locally or included in a package.json file as dependencies if you're pushing to a service such as Heroku). The following function will receive the webhook data (with a URL ending `hook` listed in the database table):

```js
app.post('/hook', function(req, res) {
//process notifications
});
```

The code inside the function will be what we want to execute when the webhook data is sent from the API. We will verify the data before we process it. To that end we begin inside the function by retrieving the authorization header and verifying it:

```js
var token = req.headers.authorization;
token = token.slice(token.indexOf('"')+1, -1);
if (!jws.verify(token, 'asecret')) { //use your secret
	console.log("verification failed");
}
else{
	//process the data
}
```

The remainder of the code will be placed in the `else` block, so that we don't process the data unless the authorization token is verified using the secret we set in the webhook database table entry. See the [Authorization doc](https://github.com/mozilla/badgekit-api/blob/update-docs/docs/authorization.md) for more details.

Inside the `else` block, we can carry out another verification check:

```js
var decodedToken;
try {
	decodedToken = jws.decode(token); 
	if (decodedToken.payload.body.hash !== crypto.createHash('sha256').update(JSON.stringify(req.body)).digest('hex')) {
		console.log("body hash does not match token hash");
	}
	else {
		//process review data
	}
} catch(err) {
	console.log("error decoding the data");
}
```

This time we check the hash of the received body against the hash sent along with it - we will only proceed to communicate with the earner if this verification is successful as well. The rest of the code will be placed in this new `else` block.

## Processing the Data

Now that we've verified the data, we can go ahead and find out what's in there. The API will send data to the webhook URL when various events occur, but in this case we're only interested in the `review` event - this occurs when a review is submitted to the API (either via the BadgeKit Web app or another method). 

We will use a switch statement in the code example as you may later add support for the other webhook notifications. We are going to build a text string to include as the body of an email we will send to the earner, so we start it as an empty string. The data sent to the hook from the API includes many items you may wish to retrieve - the following demonstrates a relatively simple case.

```js
var action = req.body.action;
var info="";
switch(action) {
	//review event
	case 'review':
		//build badge name into email
		info+="<p>Your application for the following badge was reviewed: <strong>"+req.body.application.badge.name+"</strong></p>";
		//could include more info from the application

		//respond differently if approved or not
		if(req.body.approved){ 
			info+="<p>Great news - your application was approved!</p>";
			//include link to accept the badge - alter for your url, including badge slug
			info+="<p><a href='http://issuersite.com/accept?badge="+req.body.application.badge.slug+"'>Accept your badge</a></p>";
			//could include more data from the badge
		}
		else{
			info+="<p>Unfortunately your application was unsuccessful this time. You can re-apply for the badge any time though!</p>";
		}
		//review includes multiple feedback and comment items
		info+="<p>The reviewer included feedback for you:</p>";
		info+="<ul>";
		//comment field includes everything in the Finish page in BadgeKit Web app
		info+="<li><em>"+req.body.review.comment+"</em></li>";
		//review items array, one per criteria - build into list
		var reviewItems = req.body.review.reviewItems;
		var r;
		for(r=0; r<reviewItems.length; r++){
			info+="<li><em>"+reviewItems[r].comment+"</em></li>";
			//could also include whether each review was satisfied
		}
		info+="</ul>";
		info+="<p><strong><em>Thanks for applying!</em></strong></p>";
		break;
}
```

We use a few of the data items sent to the webhook, which includes the `action`, `application`, `review` and `approved` fields. The `application` and `review` objects provide you with various other pieces of information related to the badge application. 

As you will see if you look at the API repo code [reviews](https://github.com/mozilla/badgekit-api/blob/master/app/routes/reviews.js) and [models](https://github.com/mozilla/badgekit-api/blob/master/app/models) code, the review sent to the webhook includes multiple data items - the following is a slightly simplified example of the data the webhook URL may receive for an application review:

```json
{
	"action": "review",
	"application": 
	{
		"id": 123,
		"slug": "abcdefghijklm",
		"learner": "earner@adomain.com",
		"created": "2014-05-12T14:59:36.000Z",
		"assignedTo": null,
		"assignedExpiration": null,
		"badge": 
		{
			"id": 11,
			"slug": "civics-participation",
			"name": "Civics Participation",
			"strapline": "Successful completion of English instruction and other skills for state citizenship. Validation of work toward applying for US citizenship.",
			"earnerDescription": "As a Georgia State Civics Participation badge earner you indicate to the world your commitment to becoming a participating member of the great state of Georgia. This badge also contributes toward the completion of the requirements for US citizenship.",
			"consumerDescription": "The Georgia State Civics Participation demonstrates successful completion of English instruction and other required skills for state citizenship. It indicates completion of high school or high school training equivalency. The Civic participation badge indicates the earner has plans to continue their education at a variety of levels at Georgia Technical College. This badge acts as validation of work toward applying for US citizenship.",
			"issuerUrl": "statecivics.com",
			"rubricUrl": "",
			"timeValue": 0,
			"timeUnits": "minutes",
			"limit": 0,
			"unique": 0,
			"created": "2014-05-05T14:06:35.000Z",
			"imageUrl": "http://badgesite.com/images/badge/123",
			"type": "",
			"archived": false,
			"system": 
			{
				"id": 1,
				"slug": "badgekit",
				"url": "http://systemsite.com",
				"name": "Excellent System",
				"email": null,
				"imageUrl": null
			},

			"criteriaUrl": "http://issuersite.com/system/badgekit/badge/civics-participation/criteria",
			"criteria": 
			[
				{
					"id": 21,
					"description": "The Georgia State Civics Participation badge demonstrates the earner has met Georgia's state requirements for English instruction and additional skills for state citizenship. The earner has taken classes in English instruction as well as additional training in job readiness. It indicates completion of high school or high school training equivalency. The Civic participation badge is one step in the pathway to continued education at a variety of levels at Georgia Technical College. This badge can act as validation of work completed toward applying for US citizenship.",
					"required": 0,
					"note": ""
				}
			],

			"categories": [ ]
		},

		"processed": null,
		"evidence": [ ]
	},

	"review": 
	{
		"id": 456,
		"slug": "mnopqrstuvwxyz",
		"author": "reviewer@adomain.com",
		"comment": "Well done.\n\nBrilliant.\n\nSome things great.\n\nSome things not great.\n\n",
		"reviewItems": 
		[
			{
				"criterionId": 21,
				"satisfied": 1,
				"comment": "Perfect."
			}
		]
	},

	"approved": true
}
```


You can choose whichever data items you need to proceed with the earner's application. In the sample code above, we include the badge slug in a URL the earner will be able to click on in the email. When this happens you could create a badge instance through the API, at which point another webhook notification will be sent.

## Communicating with the Earner

You can send an email or communicate with the earner using a method of your choice. The following simplified code demonstrates a basic email function:

```js
var mail = require("nodemailer").mail;
mail({
	from: "Badge Issuer <badges@issuer.com>", //your email
	to: req.body.application.learner,
	subject: "Badge", //your subject
	generateTextFromHTML: true,
	html: info
});
```

The code builds the earner email from the data received, sending the email to that address. You can configure how much information you want to include in the email and how much you want to keep on your own site.

## BadgeKit Web App

If you're using the BadgeKit Web app, you can see how the data items within an application review are packaged in the webhook data. For example, the following screenshots show the two parts of the review interface in which the assessor includes feedback:

![Criteria Data in a Review](https://cloud.githubusercontent.com/assets/6666370/2950788/c01d60ac-da1e-11e3-9bb3-6904b96a7f99.png)
![Finish Section in a Review](https://cloud.githubusercontent.com/assets/6666370/2950802/f870b49a-da1e-11e3-874a-ffc20ab13f14.png)

Both of these are included in the `review` object sent to the webhook. The _Criteria_ section data is included in `reviewItems` and the feedback in the _Finish_ section is included in the `comment` field. Here is the simple email the code above produces:

![Review Email](https://cloud.githubusercontent.com/assets/6666370/2950858/89e584dc-da1f-11e3-8725-ba64059869ae.png)

## Next Steps

Next up we will build on the process outlined above to create a new badge instance when the earner confirms that they want to accept the badge. This will cause another notification to fire at the webhook, at which point you can again contact the earner, for example if you wish to let them carry out follow-up tasks such as pushing their badge to a backpack.