.. _index_manage:

Manage
======

The following guides cover common tasks to manage Charmed Kubeflow (CKF).

.. note:: 
    These guides are for platform operators who run CKF after it is deployed.

Learn basic operations to interact with CKF after installation:

.. toctree::
    :maxdepth: 1

    Upgrade <upgrade/index> 
    Uninstall <uninstall>
    Troubleshoot <troubleshoot>    

Learn how to manage CKF control plane:

.. toctree::
    :maxdepth: 1

    Back up <back-up-control-plane>
    Restore <restore-control-plane>

Find out how to integrate CKF with other charms:

.. toctree::
    :maxdepth: 1

    Integrate with COS <integrate-cos>
    Integrate with MinIO <integrate-minio>  
    Integrate with MLflow <integrate-mlflow>        
    Integrate with Spark <integrate-spark>                                                        
                                   
Learn how to manage profiles:

.. toctree::
    :maxdepth: 1

    Manage profiles <manage-profiles>

Explore other CKF configuration tasks:

.. toctree::
    :maxdepth: 1

    Configure High Availability for Istio Gateway <configure-ha>
    Configure Kubeflow Notebook creation page <configure-notebook-page>
    Enable HTTPS <enable-https>   
    Enable Istio CNI plugin <enable-istio-cni>
    Migrate to Istio Ambient Mesh <migrate-ambient>
	Configure user workloads to run unprivileged <configure-unprivileged-workloads>
    Configure a custom bucket for Pipelines <configure-custom-bucket-for-pipelines>
