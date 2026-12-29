.. _conf-module:

===============
Carbonio Config
===============

This sections contains example of some CLI activities that can be carried
out by the |carbonio| Config Module.

Globally Enable or Disable Login as User in the Admin Console
=============================================================

Summary
-------

The **Login as user** button (formerly **View Mail**) is hidden by default for all administrators, both global and delegated administrators.

A global administrator controls its visibility using the global attribute ``enableLoginAs``, which can be configured through the CLI.

This setting only controls the visibility of the feature in the Admin Console. It does not remove the underlying ``adminLoginAs`` permission.

Prerequisites
-------------

* You can run ``carbonio`` commands on a mailbox node as the ``zextras`` user.

Steps
-----

1. To enable the feature, run:

   .. code-block:: bash

      carbonio config set global loginAsUserDisabled false

2. To disable the feature, run:

   .. code-block:: bash

      carbonio config set global loginAsUserDisabled true

3. (Optional) To check that the change was recorded, search the mailbox log:

   .. code-block:: bash

      grep loginAsUserDisabled /opt/zextras/log/mailbox.log

Result
------

The visibility of the **Login as user** button in the Admin Console depends on the global value of ``loginAsUserDisabled``:

* ``true`` disables the feature
* ``false`` enables the feature
* Empty value (''): disables the feature, restoring the default behaviour.

Configure Access for Individual Administrators
----------------------------------------------

Once the feature is enabled globally, the global administrator can allow or prevent individual administrators from using the **Login as user** feature.
For instructions, see `Enable or Disable Login as User for an Individual Administrator </carbonio/html/adminpanel/domains/manage.html#act-adm>`_