:tocdepth: 3

.. _loki_logs:

Loki logs
=========

This guide presents the available Charmed Kubeflow (CKF) `Loki <https://grafana.com/oss/loki/>`_ logs. 

The CKF charms that use the sidecar pattern can provide log information from its workloads. 
Those that do not use it need to leverage `Promtail <https://grafana.com/docs/loki/latest/send-data/promtail/>`_ for doing so.

Loki does not provide a User Interface (UI). You can use the Grafana UI for checking Loki logs. 
See `Visualize log data <https://grafana.com/docs/loki/latest/visualize/grafana/>`_ for more details on navigating Grafana Loki. 

-----------------------
Sidecar pattern charms
-----------------------

The following CKF charms use the sidecar pattern and can provide log information from their workloads.
Select a charm's logs in the Grafana UI by its ``charm`` and ``pebble_service`` labels:

.. code-block:: text

   {pebble_service="<service>", charm="<charm name>"}

.. list-table::
   :header-rows: 1
   :widths: 23 23 27 27

   * - Charm
     - Pebble service
     - Logging
     - Source
   * - ``admission-webhook``
     - ``admission-webhook``
     - Go, `k8s.io/klog <https://pkg.go.dev/k8s.io/klog>`_
     - Not listed
   * - ``argo-controller``
     - ``argo-controller``
     - Go, `logrus <https://github.com/sirupsen/logrus>`_
     - `workflow-controller <https://github.com/argoproj/argo-workflows/blob/main/cmd/workflow-controller>`_
   * - ``dex-auth``
     - ``dex``
     - Go, `slog <https://pkg.go.dev/log/slog>`_
     - `Dex <https://github.com/dexidp/dex>`_
   * - ``envoy``
     - ``envoy``
     - C++, standard ``spdlog`` library
     - `Envoy configuration <https://github.com/kubeflow/pipelines/tree/2.4.1/third_party/metadata_envoy>`_ for the third-party `envoyproxy <https://www.envoyproxy.io/>`_ application.
   * - ``jupyter-controller``
     - ``jupyter-controller``
     - Go, `controller-runtime/pkg/log <https://pkg.go.dev/sigs.k8s.io/controller-runtime/pkg/log>`_
     - `notebook-controller <https://github.com/kubeflow/notebooks/tree/notebooks-v1/components/notebook-controller>`_
   * - ``jupyter-ui``
     - ``jupyter-ui``
     - Python, `logging <https://docs.python.org/3/library/logging.html>`_
     - `Jupyter UI <https://github.com/kubeflow/notebooks/tree/notebooks-v1/components/crud-web-apps/common>`_
   * - ``katib-controller``
     - ``katib-controller``
     - Go, `controller-runtime/pkg/log <https://pkg.go.dev/sigs.k8s.io/controller-runtime/pkg/log>`_
     - `Katib controller <https://github.com/kubeflow/katib/tree/master/cmd/katib-controller/v1beta1>`_
   * - ``katib-db-manager``
     - ``katib-db-manager``
     - Go, `k8s.io/klog <https://pkg.go.dev/k8s.io/klog>`_
     - `Katib DB manager <https://github.com/kubeflow/katib/tree/master/cmd/db-manager/v1beta1>`_
   * - ``katib-ui``
     - ``katib-ui``
     - Go, `log <https://pkg.go.dev/log>`_
     - `Katib UI <https://github.com/kubeflow/katib/tree/master/cmd/ui>`_
   * - ``kfp-api``
     - ``apiserver``
     - Go, `logrus <https://github.com/sirupsen/logrus>`_
     - `apiserver <https://github.com/kubeflow/pipelines/tree/master/backend/src/apiserver>`_
   * - ``kfp-metadata-writer``
     - ``kfp-metadata-writer``
     - Python, ``print``
     - `metadata writer <https://github.com/kubeflow/pipelines/tree/2.4.1/backend/metadata_writer>`_
   * - ``kfp-persistence``
     - ``persistenceagent``
     - Go, `logrus <https://github.com/sirupsen/logrus>`_
     - `persistence agent <https://github.com/kubeflow/pipelines/blob/master/backend/src/agent/persistence>`_
   * - ``kfp-profile-controller``
     - ``kfp-profile-controller``
     - Go, `controller-runtime <https://pkg.go.dev/sigs.k8s.io/controller-runtime>`_
     - Not listed
   * - ``kfp-schedwf``
     - ``controller``
     - Go, `logrus <https://github.com/sirupsen/logrus>`_
     - `scheduled workflow controller <https://github.com/kubeflow/pipelines/tree/master/backend/src/crd/controller/scheduledworkflow>`_
   * - ``kfp-ui``
     - ``ml-pipeline-ui``
     - TypeScript, ``console.log``
     - `KFP UI <https://github.com/kubeflow/pipelines/tree/master/frontend/server>`_
   * - ``kfp-viewer``
     - ``controller``
     - Go, `glog <https://pkg.go.dev/github.com/golang/glog>`_
     - `viewer controller <https://github.com/kubeflow/pipelines/tree/master/backend/src/crd/controller/viewer>`_
   * - ``kfp-viz``
     - ``vis-server``
     - Python, `Tornado <https://www.tornadoweb.org/en/stable/index.html>`_
     - `visualization server <https://github.com/kubeflow/pipelines/tree/2.4.1/backend/src/apiserver/visualization>`_
   * - ``knative-operator``
     - ``knative-operator``, ``knative-operator-webhook``
     - Go, `go-kit/log <https://pkg.go.dev/github.com/go-kit/log>`_ (both containers)
     - `Knative operator <https://github.com/knative/operator>`_
   * - ``kserve-controller``
     - ``kserve-controller``
     - Go, `k8s.io/klog <https://pkg.go.dev/k8s.io/klog>`_
     - `KServe controller <https://github.com/kserve/kserve/tree/master/cmd/manager>`_
   * - ``kubeflow-dashboard``
     - ``kubeflow-dashboard``
     - TypeScript, ``console.log``
     - Not listed
   * - ``kubeflow-profiles``
     - ``kubeflow-kfam``
     - Go, `logrus <https://github.com/sirupsen/logrus>`_
     - Not listed
   * - ``kubeflow-volumes``
     - ``kubeflow-volumes``
     - Python, `logging <https://docs.python.org/3/library/logging.html>`_
     - `volumes UI <https://github.com/kubeflow/notebooks/tree/notebooks-v1/components/crud-web-apps/volumes>`_
   * - ``mlmd``
     - ``mlmd``
     - C++, `google/glog <https://github.com/google/glog>`_
     - `ML Metadata <https://github.com/google/ml-metadata/tree/master/ml_metadata>`_
   * - ``oidc-gatekeeper``
     - ``oidc-authservice``
     - Go, `logrus <https://github.com/sirupsen/logrus>`_
     - `OIDC authservice <https://github.com/arrikto/oidc-authservice/blob/master>`_
   * - ``pvcviewer-operator``
     - ``pvcviewer-operator``
     - Go, `controller-runtime/pkg/log <https://pkg.go.dev/sigs.k8s.io/controller-runtime/pkg/log>`_
     - `PVC viewer controller <https://github.com/kubeflow/notebooks/tree/notebooks-v1/components/pvcviewer-controller>`_
   * - ``seldon-core``
     - ``seldon-core``
     - Go, `controller-runtime/pkg/log <https://pkg.go.dev/sigs.k8s.io/controller-runtime/pkg/log>`_
     - `Seldon Core operator <https://github.com/SeldonIO/seldon-core/tree/master/operator>`_
   * - ``tensorboard-controller``
     - ``tensorboard-controller``
     - Go, `controller-runtime/pkg/log <https://pkg.go.dev/sigs.k8s.io/controller-runtime/pkg/log>`_
     - `TensorBoard controller <https://github.com/kubeflow/notebooks/tree/notebooks-v1/components/tensorboard-controller>`_
   * - ``tensorboards-web-app``
     - ``tensorboards-web-app``
     - Python, `logging <https://docs.python.org/3/library/logging.html>`_
     - `TensorBoards web app <https://github.com/kubeflow/notebooks/tree/notebooks-v1/components/crud-web-apps/tensorboards>`_

--------------------------
Non sidecar pattern charms
--------------------------

The following CKF charms do not use the sidecar pattern and cannot use the log forwarding principle:

* Istio-gateway
* Istio-pilot
* Knative-eventing
* Knative-serving
* Metacontroller
* Training-operator

For monitoring these charms, you can use `Promtail <https://grafana.com/docs/loki/latest/send-data/promtail/>`_.

.. _promtail_configuration:

~~~~~~~~~~~~~~~~~~~~~~~~
Promtail configuration
~~~~~~~~~~~~~~~~~~~~~~~~

You can configure Promtail for a more efficient log collection, avoiding scraping all logs within the clusters and adding the correct Juju topology.

To do so, you need to configure the following: 

1. Clients section
1. Scrape jobs configuration

^^^^^^^^^^^^^^^
Clients section
^^^^^^^^^^^^^^^

The clients section requires adding:

* The ``<URL>`` to Loki.
* The Juju model name ``<JUJU_MODEL>``.
* The Juju model uuid ``<JUJU_MODEL_UUID>``. 

.. code-block:: bash

  clients:
    - url: <URL>
      external_labels:
        juju_model: <JUJU_MODEL>
        juju_model_uuid: <JUJU_MODEL_UUID>

The URL is required for accessing the Loki server. The external labels are part of the Juju topology required for querying logs. 

The Loki URL can be obtained as follows: 

.. code-block:: bash

  juju show-unit grafana-agent-k8s/0 -m cos-controller:cos --endpoint logging-consumer | yq '.[]."relation-info".[]."related-units".[].data.endpoint | fromjson | .url'

The Juju model name is always ``kubeflow`` in this use case. You can obtain the Juju model uuid as follows:

.. code-block:: bash

  juju models --format json | jq '.models.[] | select(."short-name"=="kubeflow") | ."model-uuid"'

^^^^^^^^^^^^^^^^^^^^^^^^^^
Scrape jobs configuration
^^^^^^^^^^^^^^^^^^^^^^^^^^

You can configure Promtail to optimize your scrape jobs. 
To do so, you need to follow these steps: 

1. Define a namespace for the `kubernetes_sd_config <https://prometheus.io/docs/prometheus/latest/configuration/configuration/#kubernetes_sd_config>`_.
2. Define a `label selectors <https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/#label-selectors>`_ to scrape only required Pods. This is recommended to save resources.
3. [Optional] Enable all original labels from Pods via `relabel_configs <https://github.com/grafana/loki/blob/v3.4.0/docs/sources/send-data/promtail/configuration.md#scrape_configs>`_ and action labelmap.
4. [Optional] Add the rest of Juju topology to each log via `pipeline stages and static_labels <https://github.com/grafana/loki/blob/v3.4.0/docs/sources/send-data/promtail/stages/static_labels.md>`_.

Here's an example of scrape jobs for `istio-pilot <https://charmhub.io/istio-pilot>`_ and `istio-gateway <https://charmhub.io/istio-gateway>`_ controllers:

.. code-block:: bash

  - job_name: istio
    kubernetes_sd_configs:
      - role: pod
        namespaces:
          names:
            - kubeflow
        selectors:
          - role: pod
            label: "app in (istio-ingressgateway, istiod)"
    relabel_configs:
      - action: replace
        source_labels:
          - __meta_kubernetes_pod_container_name
        target_label: workload
      - action: labelmap
        regex: __meta_kubernetes_pod_label_(.+)
      - action: replace
        source_labels:
          - __meta_kubernetes_namespace
        target_label: namespace
      - action: replace
        source_labels:
          - __meta_kubernetes_pod_name
        target_label: pod
      - source_labels:
          - __meta_kubernetes_pod_node_name
        target_label: __host__
      - replacement: /var/log/pods/*$1/*.log
        separator: /
        source_labels:
          - __meta_kubernetes_pod_uid
          - __meta_kubernetes_pod_container_name
        target_label: __path__
    pipeline_stages:
      - labeldrop:
        - filename
      - match:
          selector: '{app="istio-ingressgateway"}'
          stages:
            - static_labels:
                juju_application: istio-ingressgateway
                juju_unit: istio-ingressgateway/0
                charm: istio-gateway
      - match:
          selector: '{app="istiod"}'
          stages:
            - static_labels:
                juju_application: istio-pilot
                juju_unit: istio-pilot/0
                charm: istio-pilot

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Full example of Promtail deployment
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This section provides an example that monitors all non sidecar pattern charms. 
You can check their logs through the Grafana UI using the query:

.. code-block:: bash

  {juju_model="kubeflow", charm=~"istio-pilot|istio-gateway|knative-serving|knative-eventing|metacontroller-operator|training-operator"}

Use the example code by specifying your :ref:`Promtail configuration <promtail_configuration>`.

This Promtail deployment ``.yaml`` file can be applied to the ``kubeflow`` model as follows:
 
.. code-block:: bash

  kubectl apply -f ./CKF_promtail.yaml -n kubeflow

Here's the code snippet:

.. code-block:: bash

    --- # Deployment.yaml
    apiVersion: apps/v1
    kind: Deployment
    metadata:
    name: promtail
    labels:
        app: promtail
    spec:
    selector:
        matchLabels:
        app: promtail
    template:
        metadata:
        labels:
            app: promtail
        spec:
        serviceAccount: promtail-serviceaccount
        containers:
            - name: promtail
            image: grafana/promtail
            args:
                - -config.file=/etc/promtail/promtail.yaml
            env:
                - name: 'HOSTNAME' # needed when using kubernetes_sd_configs
                valueFrom:
                    fieldRef:
                    fieldPath: 'spec.nodeName'
            volumeMounts:
                - name: logs
                mountPath: /var/log/pods
                - name: promtail-config
                mountPath: /etc/promtail
        volumes:
            - name: logs
            hostPath:
                path: /var/log/pods
            - name: promtail-config
            configMap:
                name: promtail-config

    --- # configmap.yaml
    apiVersion: v1
    kind: ConfigMap
    metadata:
    name: promtail-config
    data:
    promtail.yaml: |
        server:
        http_listen_port: 9080
        grpc_listen_port: 0

        clients:
        - url: http://10.64.140.43/cos-loki-0/loki/api/v1/push
            external_labels:
            juju_model: kubeflow
            juju_model_uuid: f9e6966e-d7bb-4f19-8c4e-276c95880d39

        positions:
        filename: /tmp/positions.yaml

        target_config:
        sync_period: 10s

        scrape_configs:
        - job_name: istio
            kubernetes_sd_configs:
            - role: pod
                namespaces:
                names:
                    - kubeflow
                selectors:
                - role: pod
                    label: "app in (istio-ingressgateway, istiod)"
            relabel_configs:
            - action: replace
                source_labels:
                - __meta_kubernetes_pod_container_name
                target_label: workload
            - action: labelmap
                regex: __meta_kubernetes_pod_label_(.+)
            - action: replace
                source_labels:
                - __meta_kubernetes_namespace
                target_label: namespace
            - action: replace
                source_labels:
                - __meta_kubernetes_pod_name
                target_label: pod
            - source_labels:
                - __meta_kubernetes_pod_node_name
                target_label: __host__
            - replacement: /var/log/pods/*$1/*.log
                separator: /
                source_labels:
                - __meta_kubernetes_pod_uid
                - __meta_kubernetes_pod_container_name
                target_label: __path__
            pipeline_stages:
            - labeldrop:
                - filename
            - match:
                selector: '{app="istio-ingressgateway"}'
                stages:
                    - static_labels:
                        juju_application: istio-ingressgateway
                        juju_unit: istio-ingressgateway/0
                        charm: istio-gateway
            - match:
                selector: '{app="istiod"}'
                stages:
                    - static_labels:
                        juju_application: istio-pilot
                        juju_unit: istio-pilot/0
                        charm: istio-pilot

        - job_name: knative
            kubernetes_sd_configs:
            - role: pod
                namespaces:
                names:
                    - knative-eventing
                    - knative-serving
            relabel_configs:
            - action: replace
                source_labels:
                - __meta_kubernetes_pod_container_name
                target_label: workload
            - action: labelmap
                regex: __meta_kubernetes_pod_label_(.+)
            - action: replace
                source_labels:
                - __meta_kubernetes_namespace
                target_label: namespace
            - action: replace
                source_labels:
                - __meta_kubernetes_pod_name
                target_label: pod
            - source_labels:
                - __meta_kubernetes_pod_node_name
                target_label: __host__
            - replacement: /var/log/pods/*$1/*.log
                separator: /
                source_labels:
                - __meta_kubernetes_pod_uid
                - __meta_kubernetes_pod_container_name
                target_label: __path__
            pipeline_stages:
            - labeldrop:
                - filename
            - match:
                selector: '{namespace="knative-eventing"}'
                stages:
                    - static_labels:
                        juju_application: knative-eventing
                        juju_unit: knative-eventing/0
                        charm: knative-eventing
            - match:
                selector: '{namespace="knative-serving"}'
                stages:
                    - static_labels:
                        juju_application: knative-serving
                        juju_unit: knative-serving/0
                        charm: knative-serving

        - job_name: metacontroller
            kubernetes_sd_configs:
            - role: pod
                namespaces:
                names:
                    - kubeflow
                selectors:
                - role: pod
                    label: "app.kubernetes.io/name=metacontroller-operator"
            relabel_configs:
            - action: replace
                source_labels:
                - __meta_kubernetes_pod_container_name
                target_label: workload
            - action: labelmap
                regex: __meta_kubernetes_pod_label_(.+)
            - action: replace
                source_labels:
                - __meta_kubernetes_namespace
                target_label: namespace
            - action: replace
                source_labels:
                - __meta_kubernetes_pod_name
                target_label: pod
            - source_labels:
                - __meta_kubernetes_pod_node_name
                target_label: __host__
            - replacement: /var/log/pods/*$1/*.log
                separator: /
                source_labels:
                - __meta_kubernetes_pod_uid
                - __meta_kubernetes_pod_container_name
                target_label: __path__
            pipeline_stages:
            - labeldrop:
                - filename
            - static_labels:
                juju_application: metacontroller-operator
                juju_unit: metacontroller-operator/0
                charm: metacontroller-operator

        - job_name: training-operator
            kubernetes_sd_configs:
            - role: pod
                namespaces:
                names:
                    - kubeflow
                selectors:
                - role: pod
                    label: "control-plane=kubeflow-training-operator"
            relabel_configs:
            - action: replace
                source_labels:
                - __meta_kubernetes_pod_container_name
                target_label: workload
            - action: labelmap
                regex: __meta_kubernetes_pod_label_(.+)
            - action: replace
                source_labels:
                - __meta_kubernetes_namespace
                target_label: namespace
            - action: replace
                source_labels:
                - __meta_kubernetes_pod_name
                target_label: pod
            - source_labels:
                - __meta_kubernetes_pod_node_name
                target_label: __host__
            - replacement: /var/log/pods/*$1/*.log
                separator: /
                source_labels:
                - __meta_kubernetes_pod_uid
                - __meta_kubernetes_pod_container_name
                target_label: __path__
            pipeline_stages:
            - labeldrop:
                - filename
            - static_labels:
                juju_application: training-operator
                juju_unit: training-operator/0
                charm: training-operator

    --- # Clusterrole.yaml
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRole
    metadata:
    name: promtail-clusterrole
    rules:
    - apiGroups: [""]
        resources:
        - nodes
        - services
        - pods
        verbs:
        - get
        - watch
        - list

    --- # ServiceAccount.yaml
    apiVersion: v1
    kind: ServiceAccount
    metadata:
    name: promtail-serviceaccount

    --- # Rolebinding.yaml
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRoleBinding
    metadata:
    name: promtail-clusterrolebinding
    subjects:
    - kind: ServiceAccount
        name: promtail-serviceaccount
        namespace: kubeflow
    roleRef:
        kind: ClusterRole
        name: promtail-clusterrole
        apiGroup: rbac.authorization.k8s.io



