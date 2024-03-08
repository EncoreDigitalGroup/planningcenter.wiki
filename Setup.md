# Setting up the Planning Center Client

At the top of your file, add the following code:

```php
use EncoreDigitalGroup\PlanningCenter\PlanningCenterClient;
use EncoreDigitalGroup\PlanningCenter\ClientConfiguration;
```

The first thing we need to do is to create an instance of `ClientConfiguration`.
```php
$PlanningCenterClientConfiguration = new ClientConfiguration();
```

To authenticate to the Planning Center API, you need to configure the client with an access token.
```PHP
$PlanningCenterClientConfiguration->setAuthorization('Basic PCO_APPLICATION_ID:PCO_APPLICATION_SECRET');
```
Currently, the client only supports Basic Authentication, but OAuth Authentication is on the roadmap. Once released, this documentation will reflect that.

Now we can create the PlanningCenterClient like so:
```php
$PlanningCenterClient = new PlanningCenterClient($PlanningCenterClientConfiguration);
```

<note>
In the event that the API returns an error, the client will retry the request up to 5 times for a grand total of 6 requests. After the 6th request, the client will return the error to your application. 
</note>

<tip><a href="02-Change-the-API-Version.md">How to change the API Version</a></tip>

# Changing the Planning Center API Version

The PlanningCenterClient allows you to change the Planning Center API Version. Planning Center has its own method of
setting the default API version that your application will use. We have defined default API versions to support this
SDK better. They are listed below:

<list>
<li>PCO Calendar: 2021-07-20</li>
<li>PCO Groups: 2023-07-10</li>
<li>PCO People: 2023-02-15</li>
</list>

To change the API Version that the SDK will use, use the following methods:
```php
$PlanningCenterClientConfiguration->setCalendarApiVersion('2021-07-20');
$PlanningCenterClientConfiguration->setGroupsApiVersion('2023-07-10');
$PlanningCenterClientConfiguration->setPeopleApiVersion('2023-02-15');
```

These methods are only required if you wish to change the version of the Planning Center API your application uses.
To revert the default, simply don't pass a value into any one of these methods.

```php
$PlanningCenterClientConfiguration->setCalendarApiVersion();
$PlanningCenterClientConfiguration->setGroupsApiVersion();
$PlanningCenterClientConfiguration->setPeopleApiVersion();
```
