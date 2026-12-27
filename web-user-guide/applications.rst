.. _applications_management:

Applications Management
=======================

An application is an external system that can use Agate as a central authentication system. Once an application is registered in agate, it can use its credentials (name and key) to connect with agate. See also :ref:`domain-application` domain documentation.

When Agate delegates the authentication to an external :ref:`oidc_realm` or when using OAuth2 service (see :ref:`oauth`), the redirect URI must be set so that Agate performs the redirect to a known application after successful authentication. Wildcard ``*`` can be used in this configured redirect URI.

The application pages are: the list of applications page and application view and edit pages.

Permissions
-----------

Users with ``agate-administrator`` role can access these pages.

.. _default-applications:

Default Applications
--------------------

Agate creates the ``amber``, ``opal`` and ``mica`` applications at first start, along with their groups. From version 5.1.6, they are created without a key: an application cannot connect to Agate until its key is set.

To connect one of these applications:

* edit it in Agate and set a key: the edit dialog can generate one,
* set the same key in the application: ``org.obiba.realm.service.key`` in Opal, ``agate.application.key`` in Mica (or the ``AGATE_APPLICATION_KEY`` environment variable with their Docker images).

.. warning::

  Up to version 5.1.5, these applications were created with the publicly known key ``changeit``. Anyone who can reach Agate can use this key to list the users of an application and to sign up in its groups. **Upgrading does not change the existing keys**: set a new key for each of the three applications, including the ones that are not used, then review the users of these applications and the members of their groups. From version 5.1.6, Agate logs a warning at startup for each application that still uses this key.

Operations
----------

Add an application
~~~~~~~~~~~~~~~~~~

Creates a new application that can access agate with the defined name and key. The application name has to be unique in agate.

Edit an application
~~~~~~~~~~~~~~~~~~~

Edits an application's properties. The name can not be changed. The current key is not shown: leave the field empty to keep it, or enter a new key to replace it. The key must then be changed in the application as well.

The **Fallback notification templates** property is the templates folder from which the notification templates missing in the application's own folder are taken (for instance the ``mica`` folder for a Mica server registered with another name). "None" means no fallback.

Notification templates
~~~~~~~~~~~~~~~~~~~~~~

The application page lists the templates of the notification emails that the application can request Agate to send to its users. These templates are located in the **notifications/<application ID>** folder. Each template is presented with its state:

* **Default**, the template provided with Agate,
* **Custom**, a template that was added,
* **Overridden**, a custom template replacing the default one,
* **Inherited from <folder>**, a template of the fallback folder, not defined in the application's folder.

The template editor offers:

* **Edit**: the `FreeMarker <https://freemarker.apache.org/>`_ template source, with syntax highlighting. The template is validated before being saved. Saving an inherited template creates a copy of it in the application's folder.
* **Preview**: the HTML rendering of the template being edited (not necessarily saved), with the current user as the recipient, in the selected language (one of the configured languages; defaults to the template name suffix, if any). The statements using variables that are provided by the application when requesting the notification are skipped.

Removing a custom template restores the default or inherited one, if any. The edited templates are saved in the **AGATE_HOME/conf/templates/notifications/<application ID>** folder.

Delete an application
~~~~~~~~~~~~~~~~~~~~~

An application can be deleted only if there are no groups or users associated with it.
