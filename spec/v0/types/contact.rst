.. _contact-type:

Contact
*******

A Contact is a mapping with the following keys:

-  ``name`` - **mandatory** - This key contains the name of one of the
   technical contacts: a person or a team. Do NOT populate this key with
   broad contacts that are not specific to the project, such as generic
   contact points for an entire organisation.
-  ``email`` - This key contains the e-mail address of the technical
   contact. It is RECOMMENDED to use an e-mail address attended by the
   maintainers of the project, whether an individual or a group address.
   Do NOT use broad contacts that are not specific to the project, such
   as generic contact points like “info@example.com”.
-  ``phone`` - phone number. It SHOULD include the international
   prefix, following the `E.164 <https://www.itu.int/rec/T-REC-E.164/en>`_
   format (e.g. ``+3923113215112``). This has to be a string.
-  ``affiliation`` - This key contains an explicit affiliation
   information for the technical contact. In case of multiple
   maintainers, this can be used to create a relation between each
   technical contact and each maintainer entity. It can contain for
   instance a company name, an association name, etc.
