
## Release Notes

* Move forum from Dreamhost to AWS.
* URL will change from `https://www.starwarsccg.org/forums` to `https://forum.starwarsccg.org/`

## Projects and Business Effects

> Why are we doing this?

* Forum requires stable hosting.

## Risks and Concerns

> Have you considered all issues?

* The Forum will need some DB changes to update outdated URLs.

## Release Players

> Please list the Stakeholder, developers, QA people, and/or release engineer below.

| Player       | Area         | Notes                |
| ------------ | ------------ | -------------------- |
| Devon Hubner | Website Team | **Release Engineer** |

## Change Requests

> List out the changes to be made here.
> Optionally link to a sub page if the change is complex enough or there are multiple changes covered by this release.



### Systems Affected

* SWCCG Forum.


### Reason for Change

* Dreamhost is abysmal.

### Requestor

* Devon Hubner

### Change Description

* Move Forum from Dreamhost to AWS EC2 Instance.


### Steps to Apply

#### Move site offline page in to place

```bash
mv forums forums.disabled
mv offline forums
```

#### Dump existing DB

```bash
mysqldump forums > forums-20200304-0700.sql
gzip -9 forums-20200304-0700.sql
```

#### Copy from the Dreamhost VPS to the AWS EC2 Instance

```bash
rsync -avz dreamhost:starwarsccg.org/forums.1/ forum.starwarsccg.org/
```

#### Load the DB

```bash
gunzip forums-20200304-0700.sql
mysql forum < forums-20200304-0700.sql
```



#### Update the URLs in the database

```sql



UPDATE phpbb3_users
  SET user_sig = replace(user_sig, 'http://www.starwarsccg.org/forums/', 
                                   'https://forum.starwarsccg.org/');

UPDATE phpbb3_users
  SET user_sig = replace(user_sig, 'https://www.starwarsccg.org/badges/', 
                                   'https://res.starwarsccg.org/badges/');

UPDATE phpbb3_users
  SET user_sig = replace(user_sig, 'http://www.starwarsccg.org/badges/', 
                                   'https://res.starwarsccg.org/badges/');


UPDATE phpbb3_users
  SET user_sig = replace(user_sig, 'http://i.imgur.com/44ulKOT.jpg', 
                                   'https://res.starwarsccg.org/badges/Playtesting.jpg');


UPDATE phpbb3_users
  SET user_sig = replace(user_sig, 'http://i.imgur.com/4Wls9m1.jpg', 
                                   'https://res.starwarsccg.org/badges/Rules Team.jpg');



UPDATE phpbb3_users
  SET user_sig = replace(user_sig, 'http://starwarsccg.org/forums/', 
                                   'https://forum.starwarsccg.org/');



UPDATE phpbb3_posts
   SET post_text = replace(post_text, 'http://www.starwarsccg.org/forums/', '/');

UPDATE phpbb3_posts
   SET post_text = replace(post_text, 'https://www.starwarsccg.org/forums/', '/');

```

### Update URLs in the Themes

```bash

grep -ir starwarsccg.org * | awk 'BEGIN{FS=":";}{print $1;}' | sort | uniq | grep -v ".bak" | awk '{print "sed -i.bak \"s/https:\\/\\/starwarsccg.org\\/forums\\/iframeResizer.contentWindow.min.js/\\/iframeResizer.contentWindow.min.js/g\" "$1; }'

grep -ir starwarsccg.org * | awk 'BEGIN{FS=":";}{print $1;}' | sort | uniq | grep -v ".bak" | awk '{print "sed -i.bak \"s/https:\\/\\/starwarsccg.org\\/forums/https:\\/\\/forum.starwarsccg.org/g\" "$1; }'

grep -ir starwarsccg.org * | awk 'BEGIN{FS=":";}{print $1;}' | sort | uniq | grep -v ".bak" | awk '{print "sed -i.bak \"s/https:\\/\\/starwarsccg.org\\/forum/https:\\/\\/forum.starwarsccg.org/g\" "$1; }'


```



#### Configure phpBB to use Amazon SES
* `email-smtp.us-east-1.amazonaws.com:587`




#### Replace the offline page on Dreamhost with a redirect to then new site

```bash
cat << EOF > .htaccess
RewriteEngine On
RewriteRule ^(.*)$ https://forum.starwarsccg.org/$1/ [R=301,L]
EOF
```



### Steps to Rollback

* re-enable forum on Dreamhost

## Test Plan

* Access forum pages
* Make forum posts
* Send private messages

## Scheduled Release Window


| Stage | Date |
| ----- | ---- |
| Planned release date into Staging?    | 2020-02-22 |
| Planned release date into Production? | 2020-03-04 |

## Approval Sign-off

> To approve, place the word `Approved` in the `Approved` column.

| Name         | Approved | Date       | Description  | Notes |
| ------------ | -------- | ---------- | ------------ | ----- |
| Devon Hubner | Approved | 2020-03-04 | Website Team |       |

## Release Results

> To be completed by the release engineer once the change has been put in place.

| Env            | Date       | Time        | Status |
| -------------- | ---------- | ----------- | ------ |
| **Staging**    | 2020-02-22 | 12:00 EST   |        |
| **Production** | 2020-03-04 | 07:00 EST   |        |


