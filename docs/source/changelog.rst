.. _`changelog`:

=========
Changelog
=========

``learning-log`` issues are filed on `GitHub <https://github.com/kevinbowen777/learning-log/issues>`_, and each ticket number here corresponds to a closed GitHub issue.

All notable changes to this project will be documented in this file.

The format is based on `Keep a Changelog <https://keepachangelog.com/en/1.0.0/>`_, and this project adheres to `Semantic Versioning <https://semver.org/spec/v2.0.0.html>`_.

This project uses `towncrier <https://towncrier.readthedocs.io/>`_ for keeping
the changelog. DO NOT commit any changes to this file.

Backward incompatible (breaking) changes should only be introduced in major versions
with advance notice in the **Deprecations** section of releases.


..
    You should *NOT* be adding new change log entries to this file, this
    file is managed by towncrier. You *may* edit previous change logs to
    fix problems like typo corrections or such.
    To add a new change log entry, please see
    https://pip.pypa.io/en/latest/development/contributing/#news-entries
    but note that in toolbox the "news/" directory is named "changelog/".

.. towncrier release notes start

learning-log 0.3.11 (2026-12-09)
================================

New features
------------

-  (`#642 <https://github.com/kevinbowen777/learning-log/642>`_): Add support for Python 3.15

-  (`#642 <https://github.com/kevinbowen777/learning-log/642>`_): Upgrade Django to 6.1.4


Security updated
----------------

- : Update django-allauth to 65.23.0

- : Update psycopg to 3.3.9

-  (`#638 <https://github.com/kevinbowen777/learning-log/638>`_): Rewrite GitHub actions with zizmor remediation


Contributor-facing changes
--------------------------

- : Update coverage to 7.17.5

- : Update djlint to 1.54.2

- : Update gunicorn to 27.0.1

-  (`#637 <https://github.com/kevinbowen777/learning-log/637>`_): Upgrade BitBucket remote repo URL

learning-log 0.3.10 (2026-11-11)
================================

Security updated
----------------

-  (`#636 <https://github.com/kevinbowen777/learning-log/636>`_): Update django-allauth to 65.22.0

-  (`#636 <https://github.com/kevinbowen777/learning-log/636>`_): Update Django to 6.1.3

-  (`#636 <https://github.com/kevinbowen777/learning-log/636>`_): Update psycopg to 3.3.8

-  (`#636 <https://github.com/kevinbowen777/learning-log/636>`_): Update pip to 26.3


Contributor-facing changes
--------------------------

-  (`#636 <https://github.com/kevinbowen777/learning-log/636>`_): Update gunicorn to 27.0.0

-  (`#636 <https://github.com/kevinbowen777/learning-log/636>`_): Update coverage to 7.17.2

-  (`#636 <https://github.com/kevinbowen777/learning-log/636>`_): Update djlint to 1.50.0

-  (`#636 <https://github.com/kevinbowen777/learning-log/636>`_): Update myst-parser to 5.2.0

learning-log 0.3.9 (2026-10-28)
===============================

Security updated
----------------

-  (`#634 <https://github.com/kevinbowen777/learning-log/634>`_): Update django-allauth to 65.20.1

-  (`#634 <https://github.com/kevinbowen777/learning-log/634>`_): Update pip to 26.2.2

-  (`#634 <https://github.com/kevinbowen777/learning-log/634>`_): Update .python-version with 3.14.9, 3.13.17, 3.12.16

-  (`#634 <https://github.com/kevinbowen777/learning-log/634>`_): Update pillow to 13.0.0

-  (`#634 <https://github.com/kevinbowen777/learning-log/634>`_): Update certifi to 2026.10.23


Improved documentation
----------------------

-  (`#634 <https://github.com/kevinbowen777/learning-log/634>`_): Remove legacy license classifier


Contributor-facing changes
--------------------------

-  (`#634 <https://github.com/kevinbowen777/learning-log/634>`_): Update djlint to 1.47.1

-  (`#634 <https://github.com/kevinbowen777/learning-log/634>`_): Update nox to 2026.10.20

-  (`#634 <https://github.com/kevinbowen777/learning-log/634>`_): Update ruff rules & fix reported errors

learning-log 0.3.8 (2026-10-12)
===============================

Security updated
----------------

-  (`#629 <https://github.com/kevinbowen777/learning-log/629>`_): Update django-allauth to 65.19.7

-  (`#630 <https://github.com/kevinbowen777/learning-log/630>`_): Update Django to 6.1.2


Contributor-facing changes
--------------------------

-  (`#629 <https://github.com/kevinbowen777/learning-log/629>`_): Update werkzeug to 3.1.9

-  (`#629 <https://github.com/kevinbowen777/learning-log/629>`_): Update testing for Python 3.14.8, 3.13.16, 3.12.15

-  (`#629 <https://github.com/kevinbowen777/learning-log/629>`_): Update djlint to 1.46.4

-  (`#631 <https://github.com/kevinbowen777/learning-log/631>`_): Fix Factory DeprecationWarning

-  (`#632 <https://github.com/kevinbowen777/learning-log/632>`_): Fix CentralCovContextWarning

learning-log 0.3.7 (2026-09-26)
===============================

Improved documentation
----------------------

-  (`#574 <https://github.com/kevinbowen777/learning-log/574>`_): Add CONTRIBUTING document

-  (`#574 <https://github.com/kevinbowen777/learning-log/574>`_): Link CHANGELOG to Sphinx documentation

-  (`#574 <https://github.com/kevinbowen777/learning-log/574>`_): Restructure documentation


Contributor-facing changes
--------------------------

-  (`#574 <https://github.com/kevinbowen777/learning-log/574>`_): Update djlint to 1.46.2

-  (`#574 <https://github.com/kevinbowen777/learning-log/574>`_): Add myst-parser dependency

-  (`#574 <https://github.com/kevinbowen777/learning-log/574>`_): Update psycopg to 3.3.6

-  (`#574 <https://github.com/kevinbowen777/learning-log/574>`_),  (`#624 <https://github.com/kevinbowen777/learning-log/624>`_): Update django-allauth to 65.19.4

-  (`#623 <https://github.com/kevinbowen777/learning-log/623>`_): Replace master with main in static gh action

-  (`#624 <https://github.com/kevinbowen777/learning-log/624>`_): Update django-countries to 9.1.0

-  (`#624 <https://github.com/kevinbowen777/learning-log/624>`_): Upgrade GitHub actions to latest versions

-  (`#624 <https://github.com/kevinbowen777/learning-log/624>`_): Update djlint to 1.46.1

-  (`#626 <https://github.com/kevinbowen777/learning-log/626>`_): Fix FactoryBoy DeprecationWarning messages

-  (`#627 <https://github.com/kevinbowen777/learning-log/627>`_): Fix Coverage context warnings

learning-log 0.3.6 (2026-09-06)
===============================

Contributor-facing changes
--------------------------

-  (`#614 <https://github.com/kevinbowen777/learning-log/614>`_): Initial zizmor remediation. Pin GitHub actions to hashes.

-  (`#616 <https://github.com/kevinbowen777/learning-log/616>`_): Update gunicorn to 26.1.0

-  (`#616 <https://github.com/kevinbowen777/learning-log/616>`_): Update django-allauth to 65.19.1

-  (`#616 <https://github.com/kevinbowen777/learning-log/616>`_): Update sqlparse to 0.6.0

-  (`#616 <https://github.com/kevinbowen777/learning-log/616>`_),  (`#621 <https://github.com/kevinbowen777/learning-log/621>`_): Update nox to 2026.8.17

-  (`#621 <https://github.com/kevinbowen777/learning-log/621>`_): Update towncrier to 26.9.0

-  (`#621 <https://github.com/kevinbowen777/learning-log/621>`_): Update django-debug-toolbar to 8.0.0

-  (`#621 <https://github.com/kevinbowen777/learning-log/621>`_): Update django-allauth to 65.19.2

-  (`#621 <https://github.com/kevinbowen777/learning-log/621>`_): Update djlint to 1.45.2

-  (`#621 <https://github.com/kevinbowen777/learning-log/621>`_): Upgrade gunicorn to 26.2.0

-  (`#621 <https://github.com/kevinbowen777/learning-log/621>`_): Update psycopg to 3.3.5

-  (`#621 <https://github.com/kevinbowen777/learning-log/621>`_): Upgrade environs to 15.2.0


New features
------------

-  (`#621 <https://github.com/kevinbowen777/learning-log/621>`_): Upgrade Django to 6.1.1

learning-log 0.3.5 (2026-08-14)
===============================

Improved documentation
----------------------

-  (`#591 <https://github.com/kevinbowen777/learning-log/591>`_): Add towncrier 25.8.0.


New features
------------

-  (`#615 <https://github.com/kevinbowen777/learning-log/615>`_): Upgrade to Django 6.0.8

learning-log 0.3.4 (2026-07-28)
===============================

Contributor-facing changes
--------------------------

- : Add Python 3.14 support.

-  (`#609 <https://github.com/kevinbowen777/learning-log/609>`_): Update with Python 3.14.6 & 3.13.14.

-  (`#611 <https://github.com/kevinbowen777/learning-log/611>`_): Rename default branch to main.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#605 <https://github.com/kevinbowen777/learning-log/605>`_): Drop support for Python 3.11.


New features
------------

-  (`#573 <https://github.com/kevinbowen777/learning-log/573>`_): Upgrade Django to 6.0.7.

learning-log 0.3.3 (2025-05-01)
===============================

Contributor-facing changes
--------------------------

-  (`#510 <https://github.com/kevinbowen777/learning-log/510>`_): Upgrade PostgreSQL to 15.11.

-  (`#520 <https://github.com/kevinbowen777/learning-log/520>`_): Update Poetry to 2.1.2.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#516 <https://github.com/kevinbowen777/learning-log/516>`_): Drop Python 3.10 support.


Improved documentation
----------------------

-  (`#515 <https://github.com/kevinbowen777/learning-log/515>`_): Update Sphinx to 8.2.3.


New features
------------

-  (`#460 <https://github.com/kevinbowen777/learning-log/460>`_): Upgrade Docker image to Python 3.13 & Poetry 2.1.1.

-  (`#521 <https://github.com/kevinbowen777/learning-log/521>`_): Upgrade Django to 5.2.


Security updated
----------------

-  (`#524 <https://github.com/kevinbowen777/learning-log/524>`_): Replace safety package with pip-audit.

learning-log 0.3.2 (2025-01-06)
===============================

Contributor-facing changes
--------------------------

-  (`#457 <https://github.com/kevinbowen777/learning-log/457>`_): Add support for Python 3.13

-  (`#498 <https://github.com/kevinbowen777/learning-log/498>`_): Re-build pyproject for Poetry 2.0.


New features
------------

-  (`#490 <https://github.com/kevinbowen777/learning-log/490>`_): Upgrade Django to 5.1.4

learning-log 0.3.0 (2023-12-30)
===============================

Contributor-facing changes
--------------------------

- : Upgrade Poetry to 1.7.1.

-  (`#201 <https://github.com/kevinbowen777/learning-log/201>`_): Migrate to non-root Docker user & venv.

-  (`#214 <https://github.com/kevinbowen777/learning-log/214>`_): Update Python to 3.12.0.


Deprecations (removal in next major release)
--------------------------------------------

-  (`#362 <https://github.com/kevinbowen777/learning-log/362>`_): Drop support for Python 3.9.


Improved documentation
----------------------

- : Update Sphinx theme to Furo


New features
------------

-  (`#366 <https://github.com/kevinbowen777/learning-log/366>`_): Upgrade to Django 5.0.

learning-log 0.2.0 (2023-05-12)
===============================

Contributor-facing changes
--------------------------

-  (`#237 <https://github.com/kevinbowen777/learning-log/237>`_): Install ruff. Drop flake8-* packages.

learning-log 0.1.0 (2023-05-08)
===============================

Contributor-facing changes
--------------------------

- : Implement nox for testing

- : Mirror to GitLab.

-  (`#138 <https://github.com/kevinbowen777/learning-log/138>`_): Add support for Python 3.12.

-  (`#198 <https://github.com/kevinbowen777/learning-log/198>`_): Migrate from SQLite to PostgreSQL

-  (`#216 <https://github.com/kevinbowen777/learning-log/216>`_): Re-write for compatibility with Poetry 1.4.1.

-  (`#221 <https://github.com/kevinbowen777/learning-log/221>`_): Upgrade PostgreSQL to 15.2


Improved documentation
----------------------

- : Add Sphinx for documentation


New features
------------

-  (`#238 <https://github.com/kevinbowen777/learning-log/238>`_): Upgrade to Django 4.2.

learning-log 0.0.1 (2021-11-26)
===============================

Contributor-facing changes
--------------------------

- : Add support for Python 3.10


New features
------------

- : Support Django 4.0.4

-  (`#10 <https://github.com/kevinbowen777/learning-log/10>`_): Build Docker support for Heroku deployment.


Miscellaneous internal changes
------------------------------

- : Initial commit
