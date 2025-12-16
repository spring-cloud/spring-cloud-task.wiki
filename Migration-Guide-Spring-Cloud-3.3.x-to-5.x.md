## Single Instance Application Schema Update
As discussed in the [Spring Integration Migration Guide](https://github.com/spring-projects/spring-integration/wiki/Spring-Integration-6.x-to-7.0-Migration-Guide#new-distributedlock-api), a new feature has been introduce that allows a lock to expire.

With this change the TASK_LOCK table will need to be updated upon migration.
For example:
```
ALTER TABLE INT_LOCK ADD EXPIRED_AFTER TIMESTAMP NOT NULL;
```
