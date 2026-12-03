.. _release-notes-1-11-ubuntu3:

=====================================
Release notes for Charmed Kubeflow 1.11-ubuntu3
=====================================

.. note::

   Release date: December 3rd, 2026

This page contains the release notes for Charmed Kubeflow (CKF) 1.11-ubuntu3.

The new release delivers targeted improvements and updates across Charmed Kubeflow solutions, focusing on container image updates, bug fixes, and enhanced testing infrastructure. This release continues to build upon the solid foundation established in 1.11-ubuntu2 with stability improvements and component maintenance.

Key changes
===========

- **Enhanced KServe Serving Stack:** Upgraded KServe controller with comprehensive container image updates for all serving models (TritonServer, XGBoost, TorchServe, Paddle, Scikit-learn, LightGBM) and new support for LLM serving capabilities with ``kserve-llmisvc``, ``lws-controller``, and ``llm-integrator`` charms.

- **Updated Kubeflow Components:** Refreshed container images for core Kubeflow components including Kubeflow Dashboard, Kubeflow Profiles, and Kubeflow Notebooks to include latest 1.11 release candidates.

- **S3 Integration Improvements:** Added S3 credentials relation support in the Terraform module for easier integration with S3-compatible storage services. Fixed UI access to artifacts in non-proxy mode for MLflow.

- **CI/Infrastructure Hardening:** Updated data-platform-workflows to v53.0.0 across all charms for improved CI reliability and testing infrastructure. Fixed minio client image in integration tests for consistency.

- **Workflow and Argo Updates:** Integrated latest versions of Argo Workflow Controller and improved integration test reliability with updated client images.

Upgrade instructions
====================

Refreshing charms (from 1.11-ubuntu2)
-------------------------------------

To upgrade your charms to the ``1.11-ubuntu3`` revisions from the previous 1.11-ubuntu2 release, execute the following commands:

.. code-block:: bash

   juju refresh admission-webhook --channel="2.0/stable"
   juju refresh argo-controller --channel="3.7/stable"
   juju refresh dex-auth --channel="2.41/stable"
   juju refresh envoy --channel="2.4/stable"
   juju refresh istio-ingressgateway --channel="1.28/stable"
   juju refresh istio-pilot --channel="1.28/stable"
   juju refresh jupyter-controller --channel="1.11/stable"
   juju refresh jupyter-ui --channel="1.11/stable"
   juju refresh katib-controller --channel="0.19/stable"
   juju refresh katib-db-manager --channel="0.19/stable"
   juju refresh katib-ui --channel="0.19/stable"
   juju refresh kfp-api --channel="2.16/stable"
   juju refresh kfp-metadata-writer --channel="2.16/stable"
   juju refresh kfp-persistence --channel="2.16/stable"
   juju refresh kfp-profile-controller --channel="2.16/stable"
   juju refresh kfp-schedwf --channel="2.16/stable"
   juju refresh kfp-ui --channel="2.16/stable"
   juju refresh kfp-viewer --channel="2.16/stable"
   juju refresh kfp-viz --channel="2.16/stable"
   juju refresh knative-eventing --channel="1.16/stable"
   juju refresh knative-operator --channel="1.16/stable"
   juju refresh knative-serving --channel="1.16/stable"
   juju refresh kserve-controller --channel="0.17/stable"
   juju refresh kubeflow-dashboard --channel="2.0/stable"
   juju refresh kubeflow-profiles --channel="2.0/stable"
   juju refresh kubeflow-roles --channel="1.10/stable"
   juju refresh kubeflow-trainer --channel="2.1/stable"
   juju refresh kubeflow-volumes --channel="1.11/stable"
   juju refresh metacontroller-operator --channel="4.11/stable"
   juju refresh minio --channel="1.10/stable"
   juju refresh mlmd --channel="ckf-1.10/stable"
   juju refresh mlflow-server --channel="2.22/stable"
   juju refresh oidc-gatekeeper --channel="ckf-1.10/stable"
   juju refresh pvcviewer-operator --channel="1.11/stable"
   juju refresh resource-dispatcher --channel="2.0/stable"
   juju refresh tensorboard-controller --channel="1.11/stable"
   juju refresh tensorboards-web-app --channel="1.11/stable"
   juju refresh training-operator --channel="1.9/stable"

Validation
==========

This release has been validated on:

- Canonical K8s
- Amazon EKS (Elastic Kubernetes Service)
- Azure AKS (Azure Kubernetes Service)
- MicroK8s (on track/1.11-rc branches)

GPU testing was conducted on NVIDIA A100 GPUs.

Charm channels and revisions
=============================

The following table lists the charm channels and revisions included in this release:

.. list-table::
   :header-rows: 1
   :widths: 30 25 15 15

   * - Charm
     - Channel
     - Previous Revision
     - New Revision
   * - admission-webhook
     - 2.0/stable
     - 629
     - 667
   * - argo-controller
     - 3.7/stable
     - 939
     - 1018
   * - dex-auth
     - 2.41/stable
     - 815
     - 832
   * - envoy
     - 2.4/stable
     - 576
     - 583
   * - istio-gateway
     - 1.28/stable
     - 1623
     - 1638
   * - istio-pilot
     - 1.28/stable
     - 1562
     - 1577
   * - jupyter-controller
     - 1.11/stable
     - 1540
     - 1576
   * - jupyter-ui
     - 1.11/stable
     - 1465
     - 1500
   * - katib-controller
     - 0.19/stable
     - 1360
     - 1408
   * - katib-db-manager
     - 0.19/stable
     - 1320
     - 1368
   * - katib-ui
     - 0.19/stable
     - 1322
     - 1370
   * - kfp-api
     - 2.16/stable
     - 2759
     - 2759
   * - kfp-metadata-writer
     - 2.16/stable
     - 1825
     - 1825
   * - kfp-persistence
     - 2.16/stable
     - 2768
     - 2768
   * - kfp-profile-controller
     - 2.16/stable
     - 2733
     - 2733
   * - kfp-schedwf
     - 2.16/stable
     - 2773
     - 2773
   * - kfp-ui
     - 2.16/stable
     - 2770
     - 2770
   * - kfp-viewer
     - 2.16/stable
     - 2794
     - 2794
   * - kfp-viz
     - 2.16/stable
     - 2716
     - 2716
   * - knative-eventing
     - 1.16/stable
     - 978
     - 1021
   * - knative-operator
     - 1.16/stable
     - 940
     - 983
   * - knative-serving
     - 1.16/stable
     - 977
     - 1021
   * - kserve-controller
     - 0.17/stable
     - 1366
     - 1655
   * - kubeflow-dashboard
     - 2.0/stable
     - 1006
     - 1031
   * - kubeflow-profiles
     - 2.0/stable
     - 880
     - 921
   * - kubeflow-roles
     - 1.10/stable
     - 423
     - 430
   * - kubeflow-trainer
     - 2.1/stable
     - 69
     - 148
   * - kubeflow-volumes
     - 1.11/stable
     - 652
     - 679
   * - metacontroller-operator
     - 4.11/stable
     - 595
     - 602
   * - minio
     - 1.10/stable
     - 700
     - 709
   * - mlflow-server
     - 2.22/stable
     - 1395
     - 1643
   * - mlmd
     - ckf-1.10/stable
     - 441
     - 448
   * - oidc-gatekeeper
     - ckf-1.10/stable
     - 642
     - 642
   * - pvcviewer-operator
     - 1.11/stable
     - 485
     - 498
   * - resource-dispatcher
     - 2.0/stable
     - 611
     - 631
   * - tensorboard-controller
     - 1.11/stable
     - 715
     - 739
   * - tensorboards-web-app
     - 1.11/stable
     - 700
     - 724
   * - training-operator
     - 1.9/stable
     - 732
     - 742

Detailed Changes by Component
=============================

KServe Component (kserve-controller 1366 => 1655)
-------------------------------------------------

**New Features:**

- Added KServe LLM serving stack with new charms: ``kserve-llmisvc``, ``lws-controller``, and ``llm-integrator``
- Added S3 credentials relation to Terraform module for easier S3 integration
- Added S3 credentials relation support for KServe controller

**Bug Fixes:**

- Fixed S3 credentials relation in Terraform module (#512)
- Fixed huggingface rock integration (#524)

**Container Image Updates:**

- Tritonserver updated to 23.05
- XGBServer updated to 0.17.0
- TorchServe-KFS updated to 0.9.0
- Paddle server updated to 0.17.0
- Scikit-learn server updated to 0.17.0
- LightGBM server updated to 0.17.0
- Storage-initializer updated to 0.17.0
- KServe-controller updated to 0.17.0
- ArtExplainer updated to 0.17.0

**Documentation:**

- Added comprehensive Sphinx documentation and refreshed READMEs (#713)

Kubeflow Dashboard Component (kubeflow-dashboard 1006 => 1031)
--------------------------------------------------------------

**Container Image Updates:**

- Central Dashboard updated to 2.0.0-rc.0

**CI/Infrastructure:**

- Updated data-platform-workflows to v53.0.0 and v51.0.0

Kubeflow Profiles Component (kubeflow-profiles 880 => 921)
-----------------------------------------------------------

**Container Image Updates:**

- Profile Controller updated to 2.0.0-rc.0-ambient1
- KFAM (Kubeflow Access Management) updated to 2.0.0-rc.0

**CI/Infrastructure:**

- Updated data-platform-workflows to v53.0.0 and v51.0.0

Kubeflow Notebooks Component (jupyter-controller 1540 => 1576, jupyter-ui 1465 => 1500)
---------------------------------------------------------------------------------------

**Container Image Updates:**

- Notebook Controller updated to 1.11.0-rc.1-ambient
- CodeServer Python updated to 1.11.0-rc.0
- Jupyter Scipy updated to 1.10.0
- Jupyter TensorFlow Full updated to 1.10.0
- Jupyter Web App updated to 1.11.0-rc.1

Admission Webhook Component (admission-webhook 629 => 667)
-----------------------------------------------------------

**Container Image Updates:**

- Admission Webhook updated to 2.0.0-rc.0

**CI/Infrastructure:**

- Updated data-platform-workflows to v53.0.0 and v51.0.0

Argo Workflow Component (argo-controller 939 => 1018)
-----------------------------------------------------

**Bug Fixes:**

- Fixed minio client image in integration tests - upgraded to Chainguard minio client image (#371)
- Fixed outdated minio client image in integration tests (#358)

**Container Image Updates:**

- Workflow Controller updated to 3.7.3
- ArgoExec updated to 3.7.3

Kubeflow Volumes Component (kubeflow-volumes 652 => 679)
---------------------------------------------------------

**Bug Fixes:**

- Fixed ingress relation event observation (#275)
- Fixed CI wait for active status in ambient tests (#273)

**CI/Infrastructure:**

- Updated data-platform-workflows to v53.0.0 and v51.0.0

MLflow Server Component (mlflow-server 1395 => 1643)
-----------------------------------------------------

**Bug Fixes:**

- Fixed UI access to artifacts in non-proxy mode
- Fixed unit tests

**Container Image Updates:**

- MLflow updated to 2.22.0

**CI/Infrastructure:**

- Updated data-platform-workflows to v53.0.0 and v51.0.0
- Added coverage for artifact store access in non-proxy mode

Resource Dispatcher Component (resource-dispatcher 611 => 631)
--------------------------------------------------------------

**New Features:**

- Added ConfigMaps interface and charm (#169)
- Added manifest conflict resolution by ``(metadata.namespace, metadata.name)`` (#171)

**Bug Fixes:**

- Fixed secret passing (#155)
- Aligned secret name with other repositories (#152)

Dex Auth Component (dex-auth 815 => 832)
-----------------------------------------

**Container Image Updates:**

- Dex updated to 2.41.1

**CI/Infrastructure:**

- Updated CI to use charmcraftcache (#301)
- Updated data-platform-workflows to v51.0.0

Envoy Component (envoy 576 => 583)
-----------------------------------

**CI/Infrastructure:**

- Updated data-platform-workflows to v53.0.0 and v51.0.0

Additional Components
---------------------

**Kubeflow Roles** (kubeflow-roles 423 => 430):

- Updated data-platform-workflows to v53.0.0 and v51.0.0

**Metacontroller Operator** (metacontroller-operator 595 => 602):

- Updated data-platform-workflows to v53.0.0 and v51.0.0

**MinIO** (minio 700 => 709):

- Fixed outdated minio client image in tests (#309)
- Updated data-platform-workflows to v53.0.0 and v51.0.0

**MLMD** (mlmd 441 => 448):

- Updated data-platform-workflows to v53.0.0 and v51.0.0

**PVCViewer Operator** (pvcviewer-operator 485 => 498):

- Updated data-platform-workflows to v53.0.0 and v51.0.0

**Training Operator** (training-operator 732 => 742):

- Integrated training-operator rock image 1.9.3
- Updated data-platform-workflows to v53.0.0 and v51.0.0

**KFP Components** (No revision changes):

- All KFP components (kfp-api, kfp-metadata-writer, kfp-persistence, kfp-profile-controller, kfp-schedwf, kfp-ui, kfp-viewer, kfp-viz) remain at version 2.16/stable with no changes in this release.

**OIDC Gatekeeper** (oidc-gatekeeper 642 => 642):

- No changes in this release.

Important notes
===============

Component Stability
-------------------

All KFP components remain at stable revisions with no changes in this release, ensuring stability for existing deployments that rely on Kubeflow Pipelines functionality.

Testing Infrastructure
----------------------

This release includes improved CI/infrastructure with updated data-platform-workflows across all charms, providing better reliability for integration tests and deployment validation.

LLM Serving Support
-------------------

The enhanced KServe component now includes full support for Large Language Model (LLM) serving through new charms that enable seamless LLM model deployment and inference capabilities.

Related Documentation
=====================

For more information about upgrading and deploying Charmed Kubeflow, refer to the following resources:

- `Upgrade from 1.10 to 1.11 <https://documentation.ubuntu.com/charmed-kubeflow/latest/how-to/manage/upgrade/upgrade-1.10-1.11/>`_
- `General Installation <https://documentation.ubuntu.com/charmed-kubeflow/latest/how-to/install/general-installation/>`_
- `System Architecture <https://documentation.ubuntu.com/charmed-kubeflow/latest/explanation/system-architecture/>`_

Known issues
============

None reported for this release.

Community
=========

We would like to thank the upstream Kubeflow community for the continued support and contributions, providing relevant updates to the core components which this new release features.

We appreciate all contributors and users who provided feedback and bug reports that led to improvements in this release.
