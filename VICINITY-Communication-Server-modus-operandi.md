# VICINITY Communicatin Server communication model
The VICINITY Communication Server uses following processes provided by the Openfire XMPP server, or by means of extending its functionalities by, direct alteration of the underlying database:
* management of user accounts,
* authentication management,
* authorization and visibility management.
These processes are described in following sections of this deliverable.
## User Management
Every time a new object (a representation of a single or a set of smart energy components and/or added-value services) is registered into the VICINITY Platform, a new instance of user account is created in the Communication Server database. In order to make this possible, a [REST API plugin](https://www.igniterealtime.org/projects/openfire/plugins/restapi/readme.html) was installed and configured alongside the existing Openfire installation. The REST API contains an endpoint that makes it possible to create, edit or delete a user account automatically from [VICINITY Neighbourhood Manager](https://github.com/vicinityh2020/vicinity-neighbourhood-manager/tree/master/vicinityManager/server/services/commServer). 
## Authentication
Individual objects are authenticated against the MySQL database that is used by the Openfire installation. The authentication is facilitated by communication exchange between the Openfire server and the XMPP client implementation on the side of Open Gateway API.

## Authorization and Object Visibility
This is by far the most complex process involving the Communication Server. Reflecting the internal structure of Openfire XMPP server and the needs of VICINITY Neighbourhood Manager to instantly change the visibility among objects, it was decided that the application of the rules will be enforced by changes in groups where individual objects belong. Whether Object A can communicate with (or see at all) the Object B, depends on whether the Object A has the Object B in its contact list (in XMPP called the 'Roster'). The roster is periodically updated for all XMPP clients that are logged into the XMPP server. Applying and enforcing the visibility rules in the 
communication server component is done by management of groups the right way, so that correct records appear in rosters of respective users.
In order to understand how the groups are being managed to achieve this, there are some rules in the Openfire XMPP server that applies to each user (object) and group and the reader should become familiar with them:
* there can be indefinite number of users registered in the server (the number is of course, definite, but it is so big, that for all practical applications we can consider it as indefinite),
* there can be indefinite number of groups registered in the server,
* single user can be a member of multiple groups,
* individual groups can have 'Contact list sharing' property enabled, which means, that any user added to such group will automatically see all the users in the group,
* contacts in individual object's roster can be added either by direct request (Object A wants to add Object B into its roster - this is disabled for VICINITY Platform) or by adding them into the same group, that has 'Contact list sharing' property enabled,
•	a group with 'Contact list sharing' property enabled can share this contact list with another group.
Based on these rules defined by SHAR-Q Collaboration Web, we can define three types of groups that are being created for every registered organisation (Figure 2):
•	myOrgId_ownDevices - each organisation has a group with all its devices ('myOrgId' is replaced by the real organisation ID and is always unique),
•	myOrgId_agents - each organisation has a group with all its agents,
•	contract - when a contract between a service and other devices/services is created in the neighbourhood manager, a new group is added to the communication server. This group will contain the same devices/services that the contract, allowing all of them to see each other.
All groups have shared roster. This means that all users within a group can see each other by default. All users are added to the communication server with a username and passwords as credentials. Processes that are executed when organisations want to share their objects among each other can now be defined:
1. When an organisation is registered via the neighbourhood manager, a group with shared roster is created in the communication server. This is a group into which all its objects are subsequently added. Sharing the roster means, that the organisation's own object can see each other by default. 
2. Before any objects can be registered, an agent needs to be created in the neighbourhood manager first. Consequently, this creates a separate group in the communication Server, myOrgId_agents. This group does not directly serve any purpose when dealing with visibility, but it enables to check for authorization when an Agent executes some automated tasks.
3. When an object is created via the neighbourhood manager, a new user with the object's ID is created in the Communication Server. This user is added into myOrgId_ownDevices. 
4. When a contract is created between two organisations about sharing some of their objects, new group is created with the ID of the contract (that is generated by the neighbourhood manager). Objects that are subjected to the contract are then added into this group and become visible to each other.

It is necessary to note, that the Openfire REST API does not allow to create a group with shared roster, neither altering existing group to share the roster. This can be done only via the web based administration interface, which is of course highly impractical to be utilized automatically. However, it is possible to alter MySQL tables that are storing this information directly, even from the neighbourhood manager. The table that need to be updated after a group is created is 'ofGroupProp'. There, three new records need to be added. A record with that particular group ID in the 'groupName' column, string 'sharedRoster.displayName' in the 'name' column, and again the group ID in the 'propValue' column. Another record has the same 'groupName', string 'sharedRoster.groupList', and empty string in the 'propValue' column. The last record again has the same 'groupName', string 'sharedRoster.showInRoster' in 'name' column and string 'onlyGroup' in 'propValue'. As an example, proper records for group '3b5e1b65-af6a-48fd-8a31-2c15aa5720b4_ownDevices' look like this:
```
mysql> select * from ofGroupProp limit 10;
+--------------------------------------+---------------------------+--------------------------------------+
| groupName                            | name                      | propValue                            |
+--------------------------------------+---------------------------+--------------------------------------+
| 014e13c9-fe49-4ca5-a7b0-c90c312cf7dc | sharedRoster.displayName  | 014e13c9-fe49-4ca5-a7b0-c90c312cf7dc |
| 014e13c9-fe49-4ca5-a7b0-c90c312cf7dc | sharedRoster.groupList    |                                      |
| 014e13c9-fe49-4ca5-a7b0-c90c312cf7dc | sharedRoster.showInRoster | onlyGroup                            |
| 07938817-d522-45bd-adac-6b156de976cc | sharedRoster.displayName  | 07938817-d522-45bd-adac-6b156de976cc |
| 07938817-d522-45bd-adac-6b156de976cc | sharedRoster.groupList    |                                      |
| 07938817-d522-45bd-adac-6b156de976cc | sharedRoster.showInRoster | onlyGroup                            |
| 0bf8ad95-b635-4640-8fcc-5162a7363fa7 | sharedRoster.displayName  | 0bf8ad95-b635-4640-8fcc-5162a7363fa7 |
| 0bf8ad95-b635-4640-8fcc-5162a7363fa7 | sharedRoster.groupList    |                                      |
| 0bf8ad95-b635-4640-8fcc-5162a7363fa7 | sharedRoster.showInRoster | onlyGroup                            |
| 0d339ed0-e8f5-4933-a030-d2b73302933b | sharedRoster.displayName  | 0d339ed0-e8f5-4933-a030-d2b73302933b |
+--------------------------------------+---------------------------+--------------------------------------+
10 rows in set (0.00 sec)
```