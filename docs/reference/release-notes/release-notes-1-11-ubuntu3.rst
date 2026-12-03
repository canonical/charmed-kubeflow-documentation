Release notes for Charmed Kubeflow 1.11-ubuntu3
================================================

.. note::

   Release date: December 3rd, 2026

This page contains the release notes for Charmed Kubeflow (CKF) 1.11-ubuntu3.

The new release delivers significant enhancements across Charmed Kubeflow solutions, introducing major improvements to ML inference serving capabilities, enhancing ML platform integrations, modernizing CI/CD infrastructure, and strengthening platform stability and security. We would also like to thank the upstream Kubeflow community for the continued support and contributions, providing relevant updates to the core components which this new release features.

Key changes
===========

- **KServe Inference Server Enhancement:** Upgraded KServe controller to version 0.17 with comprehensive support for multiple ML model server implementations, including new rock images for art-explainer, storage-initializer, LGB, sklearn, paddle, TorchServe-KFS, and XGBoost servers (45 commits).
- **ML Platform Integration Improvements:** Enhanced MLflow (1395→1643), Jupyter notebook operators (jupyter-controller: 1540→1576, jupyter-ui: 1465→1500), and Katib hyperparameter tuning system with improved ML workflow capabilities.
- **Istio & Networking Infrastructure Updates:** Upgraded Istio operators (istio-gateway: 1623→1638, istio-pilot: 1562→1577) with improved mesh configuration and enhanced security controls.
- **CI/CD Pipeline Modernization:** Integrated data-platform-workflows (v51.0.0→v53.0.0) across all charms for improved reliability, security scanning, and automated testing.
- **Comprehensive Dependency Management:** Updated 25+ rock images with security patches and runtime compatibility improvements across core components.
- **Resource Dispatcher Enhancement:** Added ConfigMaps interface and improved resource management capabilities (611→631, 11 commits).
- **Admission Control Improvements:** Enhanced admission webhook with improved dependency management and control mechanisms (629→667, 10 commits).

Upgrade instructions
====================

Refreshing charms (from 1.11 or 1.10)
-------------------------------------

To upgrade your charms to the ``1.11-ubuntu3`` revisions from previous 1.11 or 1.10 releases, execute the following commands:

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
   juju refresh kubeflow-trainer --channel="1.11/stable"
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

Important notes & troubleshooting
=================================

HuggingFace Integration Fix
---------------------------

The KServe controller upgrade includes fixes for HuggingFace model integration. If you experience issues with HuggingFace models after upgrading, ensure that the kserve-controller charm is fully settled and all units are ready before deploying models.

CI/CD Pipeline Updates
----------------------

The data-platform-workflows integration introduces improved testing and security scanning. Ensure your CI/CD pipeline configurations are compatible with the new workflow structure before upgrading.

Validation exclusion
--------------------

The current release has been validated on Canonical K8s, EKS, and AKS. MicroK8s testing was not conducted due to compatibility issues with Istio charm requirements.

Charm channels and revisions
=============================

The following table lists the charm channels and revisions included in this release:


=========================  =====================  ==========
Charm                      Channel                Revision
=========================  =====================  ==========
admission-webhook          2.0/stable                    667
argo-controller            3.7/stable                   1018
dex-auth                   2.41/stable                   832
envoy                      2.4/stable                    583
istio-gateway              1.28/stable                  1638
istio-pilot                1.28/stable                  1577
jupyter-controller         1.11/stable                  1576
jupyter-ui                 1.11/stable                  1500
katib-controller           0.19/stable                  1408
katib-db-manager           0.19/stable                  1368
katib-ui                   0.19/stable                  1370
kfp-api                    2.16/stable                  2759
kfp-metadata-writer        2.16/stable                  1825
kfp-persistence            2.16/stable                  2768
kfp-profile-controller     2.16/stable                  2733
kfp-schedwf                2.16/stable                  2773
kfp-ui                     2.16/stable                  2770
kfp-viewer                 2.16/stable                  2794
kfp-viz                    2.16/stable                  2716
knative-eventing           1.16/stable                  1021
knative-operator           1.16/stable                   983
knative-serving            1.16/stable                  1021
kserve-controller          0.17/stable                  1655
kubeflow-dashboard         2.0/stable                   1031
kubeflow-profiles          2.0/stable                    921
kubeflow-roles             1.10/stable                   430
kubeflow-volumes           1.11/stable                   679
metacontroller-operator    4.11/stable                   602
minio                      1.10/stable                   709
mlflow-server              2.22/stable                  1643
mlmd                       ckf-1.10/stable               448
oidc-gatekeeper            ckf-1.10/stable               642
pvcviewer-operator         1.11/stable                   498
resource-dispatcher        2.0/stable                    631
tensorboard-controller     1.11/stable                   739
tensorboards-web-app       1.11/stable                   724
training-operator          1.9/stable                    742
=========================  =====================  ==========


Change Summary
==============

This release includes **164 commits** across **27 charms** with the following distribution:

- **Upgrade/Dependency Updates:** 48.2% (79 commits) - Version bumps, rock image integrations
- **CI/CD Pipeline Modernization:** 47.6% (78 commits) - GitHub Actions workflows, testing
- **Feature Additions:** 14.0% (23 commits) - New capabilities and model server support
- **Bug Fixes:** 7.3% (12 commits) - Issue resolutions and improvements
- **Testing Enhancements:** 6.1% (10 commits) - Test coverage and integration testing
- **Documentation Updates:** 1.8% (3 commits) - Documentation and README updates
- **Refactoring:** 0.6% (1 commit) - Code cleanup and optimization

Top Changes by Component
------------------------

1. **kserve-controller** (1366→1655) - 45 commits
   - Major ML inference serving platform update
   - New rock images for multiple model server types
   - Enhanced support for sklearn, torch, paddle, XGBoost, LGB models

2. **resource-dispatcher** (611→631) - 11 commits
   - ConfigMaps interface integration
   - Improved resource management capabilities

3. **admission-webhook** (629→667) - 10 commits
   - Enhanced admission control mechanisms
   - Dependency management improvements

4. **mlflow-server** (1395→1643) - 9 commits
   - Experiment tracking enhancements
   - Improved artifact storage and metadata management

5. **jupyter-controller** (1540→1576) - 7 commits
   - Enhanced notebook deployment capabilities
   - Improved workspace integration

Stable Components (Unchanged)
-----------------------------

The following components remain at their current stable versions in this release:

- **Kubeflow Pipelines (all components):** Unchanged (intentionally stable for compatibility)
- **MySQL-K8s:** Unchanged
- **OIDC Gatekeeper:** Unchanged

These components continue to provide reliable ML pipeline execution and authentication services without requiring updates.

Testing Recommendations
=======================

Before deploying this release to production, verify the following:

1. **KServe Model Serving**
   - Test inference with sklearn, torch, paddle, and XGBoost models
   - Validate HuggingFace model loading and serving
   - Performance benchmarking against previous version

2. **ML Workflow Management**
   - MLFlow experiment tracking and artifact storage
   - Jupyter notebook deployment and workspace integration
   - Katib hyperparameter search functionality

3. **Service Mesh & Networking**
   - Istio traffic management and routing policies
   - Service-to-service communication and mTLS
   - Network policy enforcement

4. **Platform Operations**
   - User authentication and profile management
   - Resource quota enforcement
   - Pod admission control policies

5. **CI/CD Pipeline Execution**
   - Automated charm building and testing
   - Security scanning and vulnerability detection

Related Documentation
=====================

For more information about upgrading and deploying Charmed Kubeflow, refer to the following resources:

- `Upgrade from 1.10 to 1.11 <https://documentation.ubuntu.com/charmed-kubeflow/latest/how-to/manage/upgrade/upgrade-1.10-1.11/>`_
- `General Installation <https://documentation.ubuntu.com/charmed-kubeflow/latest/how-to/install/general-installation/>`_
- `System Architecture <https://documentation.ubuntu.com/charmed-kubeflow/latest/explanation/system-architecture/>`_
