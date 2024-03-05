## DDHub Concepts

### Organisations
Organisations are the root object in the hierarchy of the TEDD platform. Organisations are administrators that govern the creation and management of [Applications](https://energyweb.atlassian.net/wiki/spaces/AEMO/pages/3658023025/TEDD+Data+Hub+Concepts#applications) and [Roles](https://energyweb.atlassian.net/wiki/spaces/AEMO/pages/3658023025/TEDD+Data+Hub+Concepts#roles), and by extension [Topics](https://energyweb.atlassian.net/wiki/spaces/AEMO/pages/3658023025/TEDD+Data+Hub+Concepts#topics) and [Channels](https://energyweb.atlassian.net/wiki/spaces/AEMO/pages/3658023025/TEDD+Data+Hub+Concepts#channels) – all of these objects are nested under the Organisation object. 

Organisations are identified by a namespace using the pattern `organisation.iam.ewc`.

### Applications
Applications are discrete namespaces that correspond to specific markets and/or use cases, within which roles, topics, and channels are configured. 

For example, EWF has an application called Switchboard. This application can be identified by the namespace `switchboard.apps.ewf.iam.ewc` where EWF is the organizational administrator of the Switchboard application. By default, all actors (i.e. companies and users within companies) participating in Switchboard will be granted access to the application and its associated [Roles](https://energyweb.atlassian.net/wiki/spaces/AEMO/pages/3658023025/TEDD+Data+Hub+Concepts#roles) and [Topics](https://energyweb.atlassian.net/wiki/spaces/AEMO/pages/3658023025/TEDD+Data+Hub+Concepts#topics).