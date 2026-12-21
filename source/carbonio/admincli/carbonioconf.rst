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

The **Login as user** button (formerly **View Mail**) can be hidden in the Admin Console.

A global administrator controls its visibility using the global attribute ``enableLoginAs``, which can be configured through the CLI.

This setting only controls the visibility of the feature in the Admin Console. It does not remove the underlying ``adminLoginAs`` permission.

Prerequisites
-------------

* You can run ``carbonio`` commands on a mailbox node as the ``zextras`` user.

Steps
-----

1. To enable the feature, run:

   .. code-block:: bash

      carbonio config set global enableLoginAs true

2. To disable the feature, run:

   .. code-block:: bash

      carbonio config set global enableLoginAs false

3. (Optional) To check that the change was recorded, search the mailbox log:

   .. code-block:: bash

      grep enableLoginAs /opt/zextras/log/mailbox.log

Result
------

The visibility of the **Login as user** button in the Admin Console depends on the global value of ``enableLoginAs``:

* ``true`` enables the feature.
* ``false`` disables the feature.
* If the global attribute is not configured, the button will potentially be visible (it will then be the specific configuration of the administrator
  account that will determine whether it will be enabled or not).

Once the feature is enabled globally, the global administrator can allow or prevent individual administrators from using the **Login as user** feature.