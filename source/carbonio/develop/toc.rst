.. _carbonio-api:

===================
 API Documentation
===================

|product| provides a set of APIs that allow developers to integrate external applications, automate operations, and interact with |product| services.

Three API technologies are available: SOAP, REST, and GraphQL. Each provides access to different functionalities and follows its own request and authentication mechanisms.

Use this page to explore the available APIs, identify the interfaces relevant to your integration, and access their technical references.

API Types
---------

.. list-table::
   :header-rows: 1

   * - API Type
     - Best For
     - Advantages
     - Notes
   * - **SOAP**
     - Full-featured operations, admin tasks, mailbox control
     - Very complete, stable
     - Most extensive API set
   * - **REST**
     - User-facing services, integrations, automation
     - Simple, widely supported
     - Resource-oriented
   * - **GraphQL**
     - Custom data retrieval, optimized queries
     - Fetch exactly what you need
     - Requires schema knowledge

All API References
------------------

Browse the complete collection of Carbonio API references to explore available SOAP, REST, and GraphQL APIs, their operations, endpoints, and technical specifications.

.. toctree::
   :maxdepth: 1

   All API References <api-reference>


Get Started with Authentication
-------------------------------

Before making API requests, learn how to authenticate and include the required authentication token.
Choose the guide for the API technology you intend to use.

.. toctree::
   :maxdepth: 1

   API Authentication <api-authentication/toc>

LDAP Attributes Reference
-------------------------

When developing integrations or interacting with Carbonio through its APIs, you may need to inspect the LDAP attributes associated with directory objects.

The `Carbonio Mailbox Attributes Table <../../../attr/index.html>`_ provides an interactive reference to mailbox server LDAP attributes and object classes, including their definitions, properties, flags, and associated object classes.







