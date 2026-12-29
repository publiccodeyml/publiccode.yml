Changelog
=========

All notable changes to this project will be documented in this file.

Unreleased
----------

Added
~~~~~

* Allow top-level experimental keys such as ``x-topics``.

Removed
~~~~~~~

* Remove the deprecated ``it/conforme`` and ``it/riuso/codiceIPA`` keys by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/316
* Remove ``government`` from ``intendedAudience/scope`` by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/305
* Remove the deprecated ``monochromeLogo``, ``inputTypes``, ``outputTypes``, ``description/[lang]/genericName``, ``legal/repoOwner`` and ``legal/authorsFile`` keys by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/325
* Remove the deprecated ``description/[lang]/videos``, ``intendedAudience/unsupportedCountries``, ``usedBy`` and ``dependsOn/open`` keys by @bfabio
* Remove country specific sections in favor of ``supports`` and ``organisation`` by @bfabio. See https://github.com/publiccodeyml/publiccode.yml/issues/259

Changed
~~~~~~~

* Require ``publiccodeYmlVersion`` to be ``"1"``.
* Reject unknown keys and null values. Omit optional keys without a
  value.
* Require arrays to be YAML sequences, including for a single item,
  with at least one item and no duplicates.
* Require string values to be YAML strings, rejecting numbers and
  booleans. Ignore surrounding whitespace, reject empty strings and
  allow line breaks only where explicitly permitted. Count characters
  using Unicode extended grapheme clusters after trimming whitespace.
* Require enumerated strings to match the listed values exactly,
  including case.
* Require e-mail addresses in RFC 5322 ``addr-spec`` form, without
  display names.
* Reject dependencies that combine ``version`` with ``versionMin`` or
  ``versionMax``.
* Require calendar dates to exist and be quoted strings in
  ``YYYY-MM-DD`` format.
* Reject repository paths that start with ``/`` or refer outside the
  repository. Require absolute HTTP or HTTPS URLs unless the key allows
  other schemes.

* Require E.164 format for ``maintenance/contacts/phone`` by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/306
* Require uppercase ISO 3166-1 alpha-2 country codes in ``intendedAudience/countries`` by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/325
* Require YAML 1.2, removing the deprecated YAML 1.1 allowance, by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/325

v0.8.0
------

Added
~~~~~

* Allow WebP and AVIF for screenshots and the logo by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/350

Changed
~~~~~~~

* Deprecate the `videos` key by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/352
* Deprecate the `government` scope by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/353
* Deprecate the `unsupportedCountries` key by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/356
* Deprecate the single string form of `isBasedOn` by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/357
* Deprecate the `dependsOn/open` key by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/358
* Deprecate `usedBy` by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/187
* Recommend the E.164 format for the `phone` key by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/348
* State that `longDescription` is Markdown by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/359

**Full Changelog**: https://github.com/publiccodeyml/publiccode.yml/compare/v0.7.0...v0.8.0

v0.7.0
------

Added
~~~~~

* Add the `supports` key by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/318

Changed
~~~~~~~

* Deprecate the country specific sections, including the Italian one, in favor of `supports` by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/318

v0.6.0
------

No changes to the standard itself. This release only contains
procedural and tooling changes (governance, CI, dependencies and
documentation infrastructure).

v0.5.0
------

Added
~~~~~

* doc(standard): make categories optional and add `other` by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/241
* Add organisation by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/229
* Add the "fundedBy" key by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/220

Changed
~~~~~~~

* Clarify presence rules for `contractors` and `contacts` by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/213
* Use pure ISO 3166-1 alpha-2 and deprecate lowercase ISO 3166-1 alpha-2 by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/227
* Deprecate it.conforme.* keys by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/223
* Deprecate legal/repoOwner by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/229
* Deprecate it/riuso/codiceIPA by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/229

**Full Changelog**: https://github.com/publiccodeyml/publiccode.yml/compare/v0.4.0...v0.5.0

v0.4.0
------

Added
~~~~~

- add regulations-and-directives category by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/186
- Add category: integrated-library-system by @nichtich in https://github.com/publiccodeyml/publiccode.yml/pull/160
- Add design and design-system categories by @libremente in https://github.com/publiccodeyml/publiccode.yml/pull/183

Changed
~~~~~~~

- deprecate AUTHORS key by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/185
- Make "releaseDate" key an optional key by @tomootes in https://github.com/publiccodeyml/publiccode.yml/pull/180

**Full Changelog**: https://github.com/publiccodeyml/publiccode.yml/compare/v0.3.0...v0.4.0

v0.3.0
------

Added
~~~~~

- Add IO key to it.piattaforme by @mspasiano in https://github.com/publiccodeyml/publiccode.yml/pull/139
- Add Whistleblowing to the software categories list by @evilaliv3 in https://github.com/publiccodeyml/publiccode.yml/pull/97
- add educational-content category by @Animtim in https://github.com/publiccodeyml/publiccode.yml/pull/88

Changed
~~~~~~~

- change the minimum length of longDescription by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/149
- remove the characters limit for features by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/148
- deprecate inputTypes and outputTypes by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/147
- make genericName optional and deprecate it by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/146
- deprecate monochromeLogo by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/144
- specify YAML 1.2 as the file format by @bfabio in https://github.com/publiccodeyml/publiccode.yml/pull/141

**Full Changelog**: https://github.com/publiccodeyml/publiccode.yml/compare/core-0.2.1...v0.3.0

[core-0.2.2] - 2019-12-13
-------------------------

Changed
~~~~~~~

-  Mandates UTF-8 as the encoding used.

[core-0.2.1] - 2019-10-10
-------------------------

Changed
~~~~~~~

-  Mandates phone numbers to be strings

[core-0.2/it-0.2] - 2019-03-13
------------------------------

Added
~~~~~

-  A new ``piattaforme`` section has been created to group the platforms
   inside of it.

Changed
~~~~~~~

-  The ``conforme/accessibile`` key becomes
   ``conforme/lineeGuidaDesign`` since it is more self-explanatory.
-  The ``conforme/interoperabile`` key becomes
   ``conforme/modelloInteroperabilita`` since it is more
   self-explanatory.
-  The ``conforme/sicuro`` key becomes
   ``conforme/misureMinimeSicurezza`` since before it was rather vague
   and incomplete.
-  The ``conforme/privacy`` key becomes ``conforme/gdpr`` since the
   ``privacy`` term is quite vague and incomplete.

Removed
~~~~~~~

-  The ``ecosistemi`` key has been removed since its values are already
   present in the ``intendedAudience/scope`` key.
-  The ``designKit`` section has been removed since we will track the
   design kits usages by means of the crawler.

[core-0.2] - 2019-03-11
-----------------------

.. _added-1:

Added
~~~~~

-  A new ``countryExtensionVersion`` key was added under each
   country-specific extension, in order to separate their versioning
   from the core.
-  The ``standalone`` value for the ``softwareType`` key was deprecated
   in favor of more specific values: ``standalone/mobile``,
   ``standalone/iot``, ``standalone/desktop``, ``standalone/web``,
   ``standalone/backend``, ``standalone/other``

.. _changed-1:

Changed
~~~~~~~

-  ``intendedAudience/onlyFor`` was renamed to
   ``intendedAudience/scope`` (with a different dictionary of values).
-  ``tags`` was replaced by ``categories`` (with a different dictionary
   of values).
-  BCP47 is now used for languages instead of ISO 639-2, thus keys under
   ``description`` will now look like ``en`` instead of ``eng``
-  ``publiccode-yaml-version`` was moved to ``publiccodeYmlVersion``
   using camelCase
-  ``maintenance/contacts`` is now mandatory only if
   ``maintenance/type`` is ``internal`` or ``community``.
-  All files ported to RST from previous MD

.. _removed-1:

Removed
~~~~~~~

-  The ``freeTags`` key was removed.

[core-0.1] - 2019-01-25
-----------------------

.. _added-2:

Added
~~~~~

-  Files for first release

The format is based on `Keep a
Changelog <https://keepachangelog.com/en/1.0.0/>`__, and this project
adheres to `Semantic
Versioning <https://semver.org/spec/v2.0.0.html>`__.
