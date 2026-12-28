.. _contact-type:

Contact
*******

A person or team responsible for the technical maintenance of the
software.

Properties:

-  ``name`` *(required)*, :ref:`string <string-type>`: The name of the
   technical contact: a person, a team or a department. Do NOT use broad
   contacts that are not specific to the project, such as a general
   organisational contact point.
-  ``email``, :ref:`e-mail address <email-type>`: The e-mail address of
   the technical contact. It is RECOMMENDED to use an e-mail address
   attended by the maintainers of the project, whether an individual or
   a group address. Do NOT use broad contacts that are not specific to
   the project, such as ``info@example.com``.
-  ``phone``, :ref:`string <string-type>`: The phone number, in
   `E.164 <https://www.itu.int/rec/T-REC-E.164/en>`_ format. It MUST
   include the international dialing prefix (e.g.
   ``"+3923113215112"``).
-  ``affiliation``, :ref:`string <string-type>`: The organisation the
   technical contact works for, such as a company or an association.
   With several maintainers, it tells which maintainer entity each
   contact belongs to.

.. code-block:: yaml
   :caption: Example

   - name: Jane Doe
     email: jane.doe@supplier.example.com
     affiliation: Example Software Ltd
     phone: "+441234567890"
