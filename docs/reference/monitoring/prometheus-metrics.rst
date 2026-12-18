.. _prometheus_metrics:

Prometheus metrics
==================

This guide presents an overview of the Charmed Kubeflow (CKF) charms that provide `Prometheus <https://prometheus.io/>`_ monitoring metrics.

All metrics can be accessed using the Prometheus or `Grafana <https://grafana.com/>`_ User Interface (UI).
See :ref:`Integrate with COS <integrate_cos>` for more information.

Select a charm's metrics in the Prometheus or Grafana UI by its ``juju_charm`` label:

.. code-block:: text

   {juju_charm="<charm name>"}

Knative Eventing and Serving use the ``knative-operator`` charm and an additional namespace label. Their metrics come from the `OpenTelemetry collector <https://opentelemetry.io/docs/collector/>`_ deployed by that charm.
The ``kubeflow-profiles`` query covers both ``profile-controller`` and ``kfam`` `Pebble <https://juju.is/docs/sdk/pebble>`_ services.

.. list-table::
   :header-rows: 1
   :widths: 20 30 50

   * - Charm or component
     - Query
     - Metrics
   * - ``argo-controller``
     - ``{juju_charm="argo-controller"}``
     - `Argo controller metrics <https://argo-workflows.readthedocs.io/en/stable/metrics/#default-controller-metrics>`_
   * - ``dex-auth``
     - ``{juju_charm="dex-auth"}``
     - Custom HTTP request count (`Dex source <https://github.com/dexidp/dex/blob/87553087591db31de96953fed038b2447924b3af/server/server.go#L332-L336>`_), `Go runtime and process metrics <https://pkg.go.dev/runtime/metrics#hdr-Supported_metrics>`_, gRPC server metrics.
   * - ``envoy``
     - ``{juju_charm="envoy"}``
     - `Listener <https://www.envoyproxy.io/docs/envoy/v1.27.5/configuration/listeners/stats>`_, `HTTP connection manager <https://www.envoyproxy.io/docs/envoy/v1.27.5/configuration/http/http_conn_man/stats>`_, `cluster manager <https://www.envoyproxy.io/docs/envoy/v1.27.5/configuration/upstream/cluster_manager/cluster_stats>`_, `server <https://www.envoyproxy.io/docs/envoy/v1.27.5/configuration/observability/statistics>`_, `access logs <https://www.envoyproxy.io/docs/envoy/v1.27.5/configuration/observability/access_log/stats>`_.
   * - ``istio-gateway``
     - ``{juju_charm="istio-gateway"}``
     - `Istio gateway metrics <https://istio.io/latest/docs/concepts/observability/>`_
   * - ``istio-pilot``
     - ``{juju_charm="istio-pilot"}``
     - `Istio pilot metrics <https://istio.io/latest/docs/concepts/observability/>`_
   * - ``jupyter-controller``
     - ``{juju_charm="jupyter-controller"}``
     - Custom notebook metrics (`Jupyter source <https://github.com/kubeflow/kubeflow/blob/bd7f250df22e144b114177536309d28651b4ddbb/components/notebook-controller/pkg/metrics/metrics.go#L25-L58>`_), `Go runtime metrics <https://pkg.go.dev/runtime/metrics#hdr-Supported_metrics>`_, `controller runtime metrics <https://book.kubebuilder.io/reference/metrics-reference>`_.
   * - ``katib-controller``
     - ``{juju_charm="katib-controller"}``
     - Custom experiment metrics (`Katib source <https://github.com/kubeflow/katib/blob/ea46a7f2b73b2d316b6b7619f99eb440ede1909b/pkg/controller.v1beta1/experiment/util/prometheus_metrics.go#L39-L62>`_), `Go runtime metrics <https://pkg.go.dev/runtime/metrics#hdr-Supported_metrics>`_, `controller runtime metrics <https://book.kubebuilder.io/reference/metrics-reference>`_.
   * - ``kfp-api``
     - ``{juju_charm="kfp-api"}``
     - Custom metrics: `resource manager <https://github.com/kubeflow/pipelines/blob/33db1284f57b5b277c95d4a44b35b1fdd830bd18/backend/src/apiserver/resource/resource_manager.go>`_, `experiment server <https://github.com/kubeflow/pipelines/blob/33db1284f57b5b277c95d4a44b35b1fdd830bd18/backend/src/apiserver/server/experiment_server.go>`_, `job server <https://github.com/kubeflow/pipelines/blob/33db1284f57b5b277c95d4a44b35b1fdd830bd18/backend/src/apiserver/server/job_server.go>`_, `pipeline server <https://github.com/kubeflow/pipelines/blob/33db1284f57b5b277c95d4a44b35b1fdd830bd18/backend/src/apiserver/server/pipeline_server.go>`_, `pipeline upload <https://github.com/kubeflow/pipelines/blob/33db1284f57b5b277c95d4a44b35b1fdd830bd18/backend/src/apiserver/server/pipeline_upload_server.go>`_, `run server <https://github.com/kubeflow/pipelines/blob/33db1284f57b5b277c95d4a44b35b1fdd830bd18/backend/src/apiserver/server/run_server.go>`_; `Go runtime and process metrics <https://pkg.go.dev/runtime/metrics#hdr-Supported_metrics>`_.
   * - ``knative-eventing``
     - ``{juju_charm="knative-operator", namespace_name="knative-eventing"}``
     - `Knative Eventing metrics <https://knative.dev/docs/eventing/observability/metrics/eventing-metrics/>`_
   * - ``knative-operator``
     - ``{juju_charm="knative-operator"}``
     - `Knative operator metrics <https://knative.dev/docs/serving/observability/metrics/collecting-metrics/>`_
   * - ``knative-serving``
     - ``{juju_charm="knative-operator", namespace_name="knative-serving"}``
     - `Knative Serving metrics <https://knative.dev/docs/eventing/observability/metrics/eventing-metrics/>`_
   * - ``kserve-controller``
     - ``{juju_charm="kserve-controller"}``
     - `Go runtime and process metrics <https://pkg.go.dev/runtime/metrics#hdr-Supported_metrics>`_, `controller runtime metrics <https://book.kubebuilder.io/reference/metrics-reference>`_.
   * - ``kubeflow-profiles``
     - ``{juju_charm="kubeflow-profiles"}``
     - Custom job metrics for `profile-controller <https://github.com/kubeflow/kubeflow/tree/48b8643bee14b8c85c3de9f6d129752bb55b44d3/components/profile-controller>`_ and `kfam <https://github.com/kubeflow/kubeflow/blob/48b8643bee14b8c85c3de9f6d129752bb55b44d3/components/access-management/kfam/monitoring.go#L24C1-L44C2>`_; `Go runtime and process metrics <https://pkg.go.dev/runtime/metrics#hdr-Supported_metrics>`_ for both services.
   * - ``metacontroller-operator``
     - ``{juju_charm="metacontroller-operator"}``
     - Custom metrics (`Metacontroller source <https://github.com/metacontroller/metacontroller/blob/f54c2335e938cabfe3c15932ac721a2f1408d9c6/pkg/metrics/http.go#L113-L165>`_), `Go runtime and process metrics <https://pkg.go.dev/runtime/metrics#hdr-Supported_metrics>`_, `controller runtime metrics <https://book.kubebuilder.io/reference/metrics-reference>`_.
   * - ``minio``
     - ``{juju_charm="minio"}``
     - `MinIO metrics <https://min.io/docs/minio/kubernetes/upstream/operations/monitoring/metrics-and-alerts.html>`_
   * - ``pvcviewer-operator``
     - ``{juju_charm="pvcviewer-operator"}``
     - `Go runtime and process metrics <https://pkg.go.dev/runtime/metrics#hdr-Supported_metrics>`_, `controller runtime metrics <https://book.kubebuilder.io/reference/metrics-reference>`_.
   * - ``seldon-core``
     - ``{juju_charm="seldon-core"}``
     - `Seldon Core operator documentation <https://docs.seldon.ai/seldon-core-1/concepts/overview#seldon-core-operator>`_
   * - ``tensorboard-controller``
     - ``{juju_charm="tensorboard-controller"}``
     - `Go runtime and process metrics <https://pkg.go.dev/runtime/metrics#hdr-Supported_metrics>`_, `controller runtime metrics <https://book.kubebuilder.io/reference/metrics-reference>`_.
   * - ``training-operator``
     - ``{juju_charm="training-operator"}``
     - Custom job metrics (`Training operator source <https://github.com/kubeflow/trainer>`_), `Go runtime and process metrics <https://pkg.go.dev/runtime/metrics#hdr-Supported_metrics>`_, `controller runtime metrics <https://book.kubebuilder.io/reference/metrics-reference>`_.
