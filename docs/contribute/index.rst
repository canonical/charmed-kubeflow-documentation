.. _contribute:

Contribute
==========

We welcome contributions to Charmed Kubeflow, from reporting problems to
changing code or documentation. Its components and documentation live in
separate repositories.

Report a problem
----------------

To report a documentation problem, `open an issue in the documentation
repository <https://github.com/canonical/charmed-kubeflow-documentation/issues>`_.
Include the page address, what is wrong or missing, and any relevant version.
For a problem with Charmed Kubeflow itself, `open an issue in the bundle
repository <https://github.com/canonical/bundle-kubeflow/issues>`_ or in the
affected component's repository.

Report security issues privately using the `Charmed Kubeflow security policy
<https://github.com/canonical/bundle-kubeflow/security/policy>`_, not in a
public issue.

Before opening a pull request
-----------------------------

For a major documentation change or a substantial code change, open an issue
in the relevant repository to discuss the approach before starting work. Keep
unrelated changes in separate pull requests where practical.

In the pull request, describe what was wrong or missing, what you changed and
why, and how you verified the result. Include any checks you could not run.
Before contributing, read and sign the `Canonical contributor agreement
<https://ubuntu.com/legal/contributors>`_.

Contribute code
---------------

Choose the repository for the part you want to change. The `bundle repository
<https://github.com/canonical/bundle-kubeflow>`_ contains the Charmed Kubeflow
bundle. Component operators have their own repositories, including
`Kubeflow Pipelines <https://github.com/canonical/kfp-operators>`_,
`notebooks <https://github.com/canonical/notebook-operators>`_ and
the `KServe controller <https://github.com/canonical/kserve-operators/tree/main/charms/kserve-controller>`_
for classic ``InferenceService`` model serving.

Follow the affected repository's README and contributor guide for its setup,
branch and test instructions. For example, the
`Pipelines <https://github.com/canonical/kfp-operators/blob/main/CONTRIBUTING.md>`_,
`notebook <https://github.com/canonical/notebook-operators/blob/main/CONTRIBUTING.md>`_,
and `KServe controller <https://github.com/canonical/kserve-operators/blob/main/charms/kserve-controller/CONTRIBUTING.md>`__
contributor guides describe their respective development environments.

The bundle repository uses `tox <https://tox.wiki/>`_ for checks. For
example, to check its code style:

.. code-block:: bash

   git clone https://github.com/canonical/bundle-kubeflow.git
   cd bundle-kubeflow
   tox -e lint

Its `tox configuration <https://github.com/canonical/bundle-kubeflow/blob/main/tox.ini>`_
also defines deployment test environments, which need a suitable Kubernetes
and Juju environment.

Contribute to the documentation
-------------------------------

The documentation source is in the `docs/ directory
<https://github.com/canonical/charmed-kubeflow-documentation/tree/track/1.10/docs>`_
of the Charmed Kubeflow documentation repository.

#. Create a branch in the documentation repository or a fork. Start from
   ``main`` for the latest documentation, or the relevant ``track/`` branch
   for a versioned update.
#. Edit the files in ``docs/`` and check your changes locally.
#. Open a pull request against the branch you started from.
#. Address review feedback. The pull request includes a documentation preview
   that reviewers can use to inspect the rendered pages.

Build and preview
~~~~~~~~~~~~~~~~~

You need Git, Make, and Python 3 with the ``venv`` module. Clone the
repository and go to its ``docs/`` directory:

.. code-block:: bash

   git clone https://github.com/canonical/charmed-kubeflow-documentation.git
   cd charmed-kubeflow-documentation/docs

To build the documentation and preview it locally, run:

.. code-block:: bash

   make run

The first run creates a virtual environment and installs the documentation
dependencies. When the build finishes, open ``http://127.0.0.1:8000`` in your
browser. To build without serving a preview, use ``make html`` instead.

Check your changes
~~~~~~~~~~~~~~~~~~

Run the relevant checks before opening a pull request:

.. code-block:: bash

   make spelling
   make woke
   make linkcheck

These check spelling, inclusive language and links, respectively. If the
spelling check flags a correct term, add it to ``docs/.custom_wordlist.txt``.
For other available checks, run ``make help``. Report any failures or checks
you could not run in the pull request.
