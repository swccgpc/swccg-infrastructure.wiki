
## Release Notes

* Setup SES in us-east-1 for `starwarsccg.org`.

## Projects and Business Effects

> Why are we doing this?

* Require SMTP server for sending eMail from Store.

## Risks and Concerns

> Have you considered all issues?

* SES must be setup in us-east-1 vs. us-east-2
* SES verification DNS settings must be added to dreamhost-hosted DNS.

## Release Players

> Please list the Stakeholder, developers, QA people, and/or release engineer below.

| Player       | Area         | Notes                |
| ------------ | ------------ | -------------------- |
| Devon Hubner | Website Team | **Release Engineer** |

## Change Requests

> List out the changes to be made here.
> Optionally link to a sub page if the change is complex enough or there are multiple changes covered by this release.



### Systems Affected

* Setting up SES for `starwarsccg.org` in us-east-1


### Reason for Change

* Need an SMTP server for sending eMail from the store.

### Requestor

* Devon Hubner

### Change Description

* Setup SES for sending eMail from store.


### Steps to Apply

1. Setup `starwarsccg.org` SES in us-east-1

### Steps to Rollback

* Delete SES setup.

## Test Plan

* Perform DNS queries to ensure they were added to the DNS:

```bash
dig  _amazonses.starwarsccg.org
dig j65ymxjipx4ybipr7hw2ojev5djstipo._domainkey.starwarsccg.org
dig mbrpjdqstutsq7jd6mmh7pszey4bwuqj._domainkey.starwarsccg.org
```

* [Check verification status from the AWS console](https://console.aws.amazon.com/ses/home?region=us-east-1#verified-sender-details:domain:starwarsccg.org)

## Scheduled Release Window


| Stage | Date |
| ----- | ---- |
| Planned release date into Staging?    | _none_ |
| Planned release date into Production? | 2020-02-22 |

## Approval Sign-off

> To approve, place the word `Approved` in the `Approved` column.

| Name         | Approved | Date       | Description  | Notes |
| ------------ | -------- | ---------- | ------------ | ----- |
| Devon Hubner | Approved | 2020-02-22 | Website Team |       |

## Release Results

> To be completed by the release engineer once the change has been put in place.

| Env            | Date       | Time        | Status |
| -------------- | ---------- | ----------- | ------ |
| **Staging**    | _none_     | _none_      |        |
| **Production** | 2020-02-22 | 12:00 EST   |        |


