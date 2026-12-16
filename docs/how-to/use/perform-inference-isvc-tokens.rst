.. _perform_inference_isvc_tokens:

Perform inference on ISVCs using access tokens
==============================================

This guide describes how to configure Charmed Kubeflow to perform inference on user owned KServe Inference Services (ISVCs) using programmatic access tokens, for example from a Jupyter Notebook.

To do so, follow these steps:

1. Create a `ServiceAccount token <https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/#bound-service-account-tokens>`_ 
from inside a Notebook server with the following parameters:

.. important::

   The ``--audience`` parameter has to be set to ``istio-ingressgateway.kubeflow.svc.cluster.local`` for requests with this token to go through,
   otherwise they can be rejected.

.. warning::

   The token is bound to the ``default-editor`` ``ServiceAccount`` that is created for every Charmed Kubeflow user:

   * Access given by the token cannot be revoked before the ``duration`` set at creation time has expired, so choose a short duration.
   * The token stops being valid if the ``default-editor`` ``ServiceAccount`` is deleted.

.. code-block:: bash

   TOKEN=$(kubectl create token \
       default-editor \
       --duration=<duration in s> \
       --audience=istio-ingressgateway.kubeflow.svc.cluster.local)

2. Pass the ``TOKEN`` to the request, for example:

.. code-block:: bash

   curl $ISVC_URL/v1/models/model-endpoint \
       -H "Authorization: Bearer $TOKEN" \
       -H 'Content-Type: <content-type>' \
       -d <data>

