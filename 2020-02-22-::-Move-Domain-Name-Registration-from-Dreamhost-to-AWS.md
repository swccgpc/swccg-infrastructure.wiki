
## Release Notes

* Move domains registered in Dreamhost to AWS.

## Projects and Business Effects

> Why are we doing this?

* As we work to migrate off of Dreamhost, the domain registration needs to be somewhere that is _not_ Dreamhost.
* AWS domain registration fees are less than Dreamhost:
  * Dreamhost domain registration costs $15.99 per year.
  * AWS domain registration costs $12 per year.

## Risks and Concerns

> Have you considered all issues?

* `Scott Lingrell` is the registration, technical, and admin contacts. Scott has been contacted so he knows to approve the domain transfer.
* DNS _(NS)_ servers will remain with Dreamhost during this process.

```bash
dig NS starwarsccg.org

starwarsccg.org.	14399	IN	NS	ns3.dreamhost.com.
starwarsccg.org.	14399	IN	NS	ns1.dreamhost.com.
starwarsccg.org.	14399	IN	NS	ns2.dreamhost.com.
```

* The current **TTL** for the domains is set to `14399 seconds`, which is approximately `4 hours`.

## Release Players

> Please list the Stakeholder, developers, QA people, and/or release engineer below.

| Player       | Area         | Notes                |
| ------------ | ------------ | -------------------- |
| Devon Hubner | Website Team | **Release Engineer** |

## Change Requests

> List out the changes to be made here.
> Optionally link to a sub page if the change is complex enough or there are multiple changes covered by this release.



### Systems Affected

* Domain Names REGISTRAR:
  * starwarsccg.org
  * swccg.org
  * swccgpc.com
  * swwork.org

### Reason for Change

* We are moving off of Dreamhost and the Domain Name Registration must be moved.

### Requestor

* Devon Hubner

### Change Description

* Change Domain Registration to AWS for the following domains:
  * starwarsccg.org
  * swccg.org
  * swccgpc.com
  * swwork.org


### Steps to Apply

1. Unlock Domains in Dreamhost
2. Register Domains in AWS, **keep `NS` settings pointing at Dreamhost for now.**
3. Approve move to AWS

### Steps to Rollback

* Move Domain Name Registration BACK to Dreamhost.

## Test Plan

* Perform DNS queries against the moved domains:

```bash
dig  www.starwarsccg.org
dig @8.8.8.8  www.starwarsccg.org

dig MX starwarsccg.org
dig @8.8.8.8 MX www.starwarsccg.org

```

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
| **Production** | 2020-02-22 | 11:00 EST   |        |


