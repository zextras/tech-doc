Carbonio Directory Attributes
=============================

This section provides a reference of Carbonio directory attributes and LDAP object classes, including their properties, flags, and metadata.

....

The `Carbonio Mailbox Attributes Table <../../../attr/index.html>`_ provides an interactive reference for exploring LDAP attributes and object classes used by the Carbonio Mailbox Server.

The table includes:

* **Attributes:** A searchable, filterable catalog of mailbox server attributes and their definitions.
* **Object Classes:** A dedicated view for browsing and inspecting LDAP object classes.
* **Faceted Filtering:** Filtering options based on class, type, flags, and state to help narrow down results.



About Carbonio attributes
-------------------------

Carbonio uses a comprehensive set of LDAP (Lightweight Directory Access Protocol) attributes
to store configuration settings, metadata, and operational information across all platform components.
These attributes define the behavior and properties of accounts, domains, distribution lists, servers, services, and other Carbonio objects.

Directory attributes control a wide range of functionality, including user account settings, authentication and security policies, mailbox
features, service configuration, quota management, server provisioning, and routing rules. Together with LDAP object classes, they form the
foundation of Carbonio's configuration model.

Administrators typically manage these attributes through the Carbonio Admin Console or by using Command Line Interface (CLI).
While many attributes are configured automatically during deployment and routine administration, understanding their purpose
and relationships can be essential when troubleshooting issues, performing advanced configurations, developing integrations, or automating
administrative tasks.

This reference provides a searchable catalog of Carbonio directory attributes and object classes, allowing administrators and developers
to quickly locate attribute definitions, identify associated object classes, review attribute properties and flags, and understand how
configuration data is stored within the Carbonio directory.