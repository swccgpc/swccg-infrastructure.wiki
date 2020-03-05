
## Release Notes

* Move store from Dreamhost to AWS.
* URL will change from `https://www.starwarsccg.org/wpstore` to `https://store.starwarsccg.org/`

## Projects and Business Effects

> Why are we doing this?

* Store requires stable hosting.

## Risks and Concerns

> Have you considered all issues?

* The Store is based on Wordpress which hardcodes full URLs in content. The URLs will need to be updated in the database.

## Release Players

> Please list the Stakeholder, developers, QA people, and/or release engineer below.

| Player       | Area         | Notes                |
| ------------ | ------------ | -------------------- |
| Devon Hubner | Website Team | **Release Engineer** |

## Change Requests

> List out the changes to be made here.
> Optionally link to a sub page if the change is complex enough or there are multiple changes covered by this release.



### Systems Affected

* SWCCG Store.


### Reason for Change

* Dreamhost is abysmal.

### Requestor

* Devon Hubner

### Change Description

* Move store from Dreamhost to AWS EC2 Instance.


### Steps to Apply

#### Move site offline page in to place

```bash
mv wpstore wpstore.disabled
mv offline wpstore
```

#### Dump existing DB

```bash
mysqldump store > store-20200303-1900.sql
gzip -9 store-20200303-1900.sql
```

#### Copy from the Dreamhost VPS to the AWS EC2 Instance

```bash
rsync -avz dreamhost:starwarsccg.org/wpstore.disabled/ store.starwarsccg.org/
```

#### Load the DB

```bash
gunzip store-20200303-1900.sql
mysql store < store-20200303-1900.sql
```
#### Update the URLs in the database

```sql
UPDATE wp_options
  SET option_value = replace(option_value, 'https://www.starwarsccg.org/wpstore', 
                                           'https://store.starwarsccg.org')
 WHERE option_name='home'
    OR option_name='siteurl';


UPDATE wp_posts
   SET post_content = replace(post_content, 'http://www.starwarsccg.org/wpstore',
                                            'https://store.starwarsccg.org');

UPDATE wp_postmeta
   SET meta_value = replace(meta_value,'https://www.starwarsccg.org/wpstore/',
                                       'https://store.starwarsccg.org/');

--
-- This trick works because the two urls are the same length.
-- the wp_postmeta table uses serialized data:
-- s:65:"http://71c.83c.myftpupload.com/wp-content/uploads/2019/04/003.png"
--
SELECT meta_value FROM wp_wgjx5g0dhb_postmeta LIMIT 1;
UPDATE wp_postmeta
   SET meta_value = replace(meta_value,'http://71c.83c.myftpupload.com',
                                       'https://res.starwarsccg.org/wp');

UPDATE wp_posts
   SET guid = replace(guid, 'http://www.starwarsccg.org', 'https://res.starwarsccg.org')
 WHERE guid LIKE '%.jpg'
    OR guid LIKE '%.pdf'
    OR guid LIKE '%.png';

UPDATE wp_posts
   SET guid = replace(guid, 'https://www.starwarsccg.org', 'https://res.starwarsccg.org')
 WHERE guid LIKE '%.jpg'
    OR guid LIKE '%.pdf'
    OR guid LIKE '%.png';

UPDATE wp_posts
   SET guid = replace(guid, 'http://71c.83c.myftpupload.com', 'https://res.starwarsccg.org')
 WHERE guid LIKE '%.jpg'
    OR guid LIKE '%.pdf'
    OR guid LIKE '%.png';


```

#### Install SMTP plugin and configure to use Amazon SES
* `email-smtp.us-east-1.amazonaws.com:587`

#### Update eMail Template

* Set logo to come from: `https://res.starwarsccg.org/wp/wp-content/uploads/2013/04/logo1.png`



#### Replace the offline page on Dreamhost with a redirect to then ew site

```bash
cat << EOF > .htaccess
RewriteEngine On
RewriteRule ^(.*)$ https://store.starwarsccg.org/$1/ [R=301,L]
EOF
```



### Steps to Rollback

* re-enable store on Dreamhost

## Test Plan

* Access store pages
* Make test purchase

## Scheduled Release Window


| Stage | Date |
| ----- | ---- |
| Planned release date into Staging?    | 2020-02-22 |
| Planned release date into Production? | 2020-03-03 |

## Approval Sign-off

> To approve, place the word `Approved` in the `Approved` column.

| Name         | Approved | Date       | Description  | Notes |
| ------------ | -------- | ---------- | ------------ | ----- |
| Devon Hubner | Approved | 2020-03-03 | Website Team |       |

## Release Results

> To be completed by the release engineer once the change has been put in place.

| Env            | Date       | Time        | Status |
| -------------- | ---------- | ----------- | ------ |
| **Staging**    | 2020-02-22 | 12:00 EST   |        |
| **Production** | 2020-03-03 | 19:00 EST   |        |


