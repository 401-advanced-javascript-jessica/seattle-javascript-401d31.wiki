What is RBAC?
RBAC is a secure method of restricting account access to authorized users. This method enables account owners to add users and assign roles. Each role has specific permissions that Rackspace has defined. RBAC enables users to perform actions based on the scope of their assigned roles.

RBAC gives customers a greater degree of control over cloud resource use, with an additional layer of system security.

RBAC has the following types of users:

Account owner - The account owner is the primary contact for the account and has full permissions to execute all capabilities for every product available. Each account has a single account owner.

Account user - The account user is a user who has been added by the account owner and has been assigned to specific product or account roles.

### Owner

* Create new users, modify existing users, and delete users.
* Make changes to contacts, including the billing contact.

What is a role?
The term role describes the level of access that is associated with a user’s account. RBAC limits risk by ensuring that users do not have access to features that extend beyond their areas of expertise or responsibility.

A role can grant access to all of the resources relating to a single product or to multiple products. RBAC does not restrict access to specific files, directories, or servers.

What roles are available through RBAC?

Multiple-product roles
Multiple-product roles grant access to resources that are associated with multiple products.

RBAC has the following multiple-product roles:

Full Access - The Full Access role has permissions to create, read, update, and delete resources within multiple designated products.

Read-only Access - The Read-only Access role has permissions to view resources within multiple designated products.

Custom roles
Custom roles enable account owners to assign users different permissions for different products. After a user is assigned custom roles, those roles can only be changed on a per-product basis.

RBAC has the following custom roles:

Product:admin - The Product Admin role has permissions to create, read, update, and delete resources for the designated product.

Product:creator - The Product Creator role has permissions to create, read, and update resources for the designated product. This role cannot delete a resource. All destructive actions are prohibited.

Product:observer - The Product Observer role has permissions to read given resources for the designated product. This role is read-only.

Account roles
Assign the following account roles to the users who manage your Rackspace customer account:

Billing:admin - The Billing Admin role has permissions to create, read, update, and delete billing and payment resources for the designated product.

Billing:observer - The Billing Observer role has permissions to read billing and payment resources for the designated product. This role is read-only.

To give a user account permissions without product permissions, use the following steps:

Log in to the Cloud Control Panel.
In the top navigation bar, click Account > User Management.
Click on the user for whom you want to assign permissions.
In the Product Permissions area, next to Rackspace Cloud Product Permissions, click Edit Permissions.

The Rackspace Cloud Permissions panel opens.

Under Access, choose Custom (Per Product Access).
In the Product Access area, ensure that all product roles are set to No Access, then click Save.
Note: A user may be assigned both a product role and an account role.

