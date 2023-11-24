## Create a New Parameter Group and Option Group

* Each Database version requires a version-specific Parameter Group and Option Group.
* There is a terraform module to create the groups.

```bash
cd swccg-infrastructure/production/61-rds-parameter-group
```

* Copy the existing terraform file(s) and create new files for the new groups. The existing groups must stay in tact until the database upgrade is complete. The old group definition files can be removed _after_ the upgrade, not before.

* For example, when upgrading from MariaDB 10.6 to 10.11, copy the `web_10_6.tf` file to create `web_10_11.tf`. Then update all the `10.6` references to be `10.11`.
* Apply the terraform to create the new parameter group(s) and option group(s).

## Upgrade the Database Engine

* The database engine major version can not be upgraded via the console. You must use the `aws` CLI:

### Find available target versions

```bash
aws rds describe-db-engine-versions --engine='mariadb'| \
  jq '.DBEngineVersions[] | "\(.DBParameterGroupFamily) \(.EngineVersion) \(.DBEngineVersionDescription)"'
```

### Upgrade the Database

```bash
aws \
  rds modify-db-instance \
    --db-instance-identifier gemp-swccg \
    --db-parameter-group-name prod-gemp-20231123143429896300000006 \
    --option-group-name prod-gemp-20231123143429895200000003 \
    --allow-major-version-upgrade \
    --auto-minor-version-upgrade \
    --engine-version 10.11.4 \
    --apply-immediately
```


