* **Amazon SES** _(Simple Email Service)_ is what powers the eMail used by the Forums.
* When an eMail bounced, **SES** will send a bounce notification to the website team.
* The bounce notification will be a JSON string looking like this:
```json
{
  "notificationType": "Bounce",
  "bounce": {
    "bounceType": "Transient",
    "bounceSubType": "General",
    "bouncedRecipients": [{
        "emailAddress": "antasirape@cassettebk.com",
        "action": "failed",
        "status": "4.4.7",
        "diagnosticCode": "smtp; 554 4.4.7 Message expired: unable to deliver in 840 minutes.<450 4.2.1 The recipient has exceeded message rate limit. Try again later.>"
      }],
    "timestamp": "2020-03-12T12:51:31.224Z",
    "feedbackId": "01000170ceccc4ca-a4c05b30-c209-4625-a656-3bd51d59d9a2-000000",
    "reportingMTA": "dsn; a48-132.smtp-out.amazonses.com"
  },
  "mail": {
    "timestamp": "2020-03-11T21:40:19.000Z",
    "source": "admin@starwarsccg.org",
    "sourceArn": "arn:aws:ses:us-east-1:230787692442:identity/starwarsccg.org",
    "sourceIp": "18.188.203.127",
    "sendingAccountId": "230787692442",
    "messageId": "01000170cb8a8591-a5b7a0b0-7995-4f55-b414-81c5d24e1e69-000000",
    "destination": ["antasirape@cassettebk.com"],
    "commonHeaders": {
      "returnPath": "admin@starwarsccg.org",
      "from":    ["SWCCGPC <admin@starwarsccg.org>"],
      "sender":  "admin@starwarsccg.org",
      "replyTo": ["SWCCGPC <admin@starwarsccg.org>"],
      "date":    "Wed, 11 Mar 2020 21:40:17 +0000",
      "to":      ["Hordducking <antasirape@cassettebk.com>"],
      "messageId": "<8401b6462c771adde87e409480647735@www.starwarsccg.org>",
      "subject": "Welcome to \"Star Wars CCG Players Committee Forums\""
    }
  }
}
```
* As we have received 20 or so bounce notifications from that domain, `cassettebk.com`, within a 5 day time period, it is reasonable to presume that we're either being spammed or somebody is trying quite unsuccessfully to signup.
* Out of curiosity, we can investigate the domain a little bit:
  1. We see that the domain was registered through NameBright and has private registration setup, so we can't get any insight on the owner from `whois`.
```bash
whois cassettebk.com

Registrant Email: CassetteBk.com@NameBrightPrivacy.com
Admin Name: Private Registration
```
  2. We see that domain is using CloudFlare for DNS and has no root-level or www A records.
```bash
dig NS cassettebk.com
dig cassettebk.com
dig www.cassettebk.com

cassettebk.com.		21599	IN	NS	jule.ns.cloudflare.com.
cassettebk.com.		21599	IN	NS	sri.ns.cloudflare.com.

```
  3. We can safely conclude that this domain exists for spamming alone and needs to be banned.

## Ban the domain on our Forums

* Go to ACP
* Users and groups
* Ban e-mails
* Fill in the following in order to ban a specific domain name: `*@cassettebk.com`

