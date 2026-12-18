:tocdepth: 2

.. _get_started:

Get started
===========

This guide describes how you can get started with Charmed Kubeflow (CKF), from deploying to accessing it. 
It is intended for platform operators, data scientists and ML engineers.

CKF provides a simple, out-of-the-box way to deploy Kubeflow. 
It sets default configurations, while still providing flexibility to configure it as you like.

.. note::
    This tutorial deploys the latest supported version of CKF. 
    For using other versions, check :ref:`Supported versions <supported_kubeflow_versions>` for compatibility with Kubernetes and Juju.

Requirements
------------

* Ubuntu 22.04 or later.
* A host machine with at least a 4-core CPU processor, 32GB RAM and 50GB of disk space available.

Install and configure dependencies
----------------------------------

CKF relies on:

* `Kubernetes`_ (K8s). This tutorial uses `MicroK8s`_, an open-source zero-ops lightweight distribution of Kubernetes, to run a K8s cluster.
* A software orchestration engine. This tutorial uses `Juju`_ to deploy and manage the Kubeflow components.
 
Install MicroK8s
~~~~~~~~~~~~~~~~~

.. note::
    This tutorial deploys the latest version of K8s supported in CKF. 
    For using other versions, check :ref:`Supported versions <supported_kubeflow_versions>` for compatibility with Juju. 
    If you have already installed MicroK8s, you may skip some steps within this section. 


MicroK8s can be installed using `snap`_ as follows:

.. code-block:: bash

    sudo snap install microk8s --channel=1.32/stable --classic

After MicroK8s is installed, you need sufficient permissions to access it. 
Grant those as follows:

.. code-block:: bash

    sudo usermod -a -G microk8s $USER

To refresh the permissions, restart your machine or run the following command:

.. code-block:: bash

    newgrp microk8s

See `Get started with MicroK8s <https://microk8s.io/docs/getting-started>`_ for more details about installing MicroK8s.

Configure MicroK8s
~~~~~~~~~~~~~~~~~~

For deploying CKF, additional features from the default ones that come with MicroK8s are needed. 
These can be installed as MicroK8s `add-ons <https://microk8s.io/docs/addons>`_. 
Run the following command to enable them:

.. code-block:: bash

    sudo microk8s enable dns hostpath-storage metallb:10.64.140.43-10.64.140.49 rbac

To confirm that all add-ons are successfully enabled, check the MicroK8s status as follows:

.. code-block:: bash

    microk8s status

.. note::
    The add-ons configuration may take a few minutes to complete before they are listed as ``enabled``.

Install Juju
~~~~~~~~~~~~

.. note::
    This tutorial uses Juju 3.6. 
    For using other versions, check :ref:`Supported versions <supported_kubeflow_versions>` for compatibility with K8s. 
    If you have already installed Juju, you may skip some steps within this section. 


Juju can be installed using snap as follows:

.. code-block:: bash

    sudo snap install juju --channel=3.6/stable

On some machines, there might be a missing folder required for Juju. To ensure this folder exists, create it as follows:

.. code-block:: bash

    mkdir -p ~/.local/share

See `Get started with Juju <https://juju.is/docs/juju/tutorial>`_ for more details about installing Juju.

Configure Juju
~~~~~~~~~~~~~~

Enable MicroK8s for Juju as follows:

.. code-block:: bash

    microk8s config | juju add-k8s my-k8s --client

Next, deploy a Juju controller to your MicroK8s cluster:

.. code-block:: bash

    juju bootstrap my-k8s uk8sx

.. note::
    The controller may take a few minutes to deploy.

The Juju controller is used to deploy and control the Kubeflow components.
You now need to create a Kubeflow model for the Juju controller as follows:

.. code-block:: bash

    juju add-model kubeflow

.. note::
    The model name must be ``kubeflow``.

Deploy CKF
----------

.. note::

    Older versions of MicroK8s were setting low ``inotify`` limits, that did not comply
    with Kubeflow needs. Please make sure that ``fs.inotify.max_user_instances`` is larger than ``1024`` and
    ``fs.inotify.max_user_watches`` is larger than ``655360``. To change these values use ``sysctl``
    commands, e.g. ``sudo sysctl <key>=<value>``.

To deploy CKF with Juju, run the following command:

.. code-block:: bash

    juju deploy kubeflow --trust --channel=1.10/stable

.. note::
    The deployment may take a few minutes to complete.

Once the deployment is completed, you get a message like the following:

.. code-block:: text
   :class: no-copybutton

    Deploy of bundle completed.

.. note::
    After the deployment, the bundle components need some time to initialise and establish communication with each other. 
    This process may take up to 20 minutes.

Check the status of the components as follows:

.. code-block:: bash

    juju status

Use the ``watch`` option to continuously track their status:

.. code-block:: bash

    juju status --watch 5s

You should expect an output like this:

.. code-block:: text
   :class: no-copybutton

    Model 	Controller  Cloud/Region  	Version  SLA      	Timestamp
    kubeflow  uk8sx   	my-k8s/localhost  3.6.4	unsupported  16:12:02Z

    App                  	Version              	Status  Scale  Charm                	Channel      	Rev  Address     	Exposed  Message
    admission-webhook                             	active  	1  admission-webhook    	1.10/stable   	411  10.152.183.153  no  	 
    argo-controller                               	active  	1  argo-controller      	3.4/stable   	683  10.152.183.168  no  	 
    dex-auth                                      	active  	1  dex-auth             	2.41/stable  	641  10.152.183.184  no  	 
    envoy                                         	active  	1  envoy                	2.4/stable   	364  10.152.183.74   no

    Unit                    	Workload  Agent  	Address 	Ports      	Message
    admission-webhook/0*    	active	idle   	10.1.80.9             	 
    argo-controller/0*      	active	idle   	10.1.80.10            	 
    dex-auth/0*             	active	idle   	10.1.80.11            	 
    envoy/0*                	active	idle   	10.1.80.14

CKF is ready when all the applications and units are in ``active`` status.  
During the configuration process, some of the components may momentarily change to a ``blocked`` or ``error`` state. 
This is an expected behaviour that should resolve as the bundle configures itself. 

Access your deployment
----------------------

You can interact with CKF using a dashboard, accessed through an IP address.

Configure dashboard access
~~~~~~~~~~~~~~~~~~~~~~~~~~

To enable authentication for the dashboard, set a username and password as follows:

.. code-block:: bash

    juju config dex-auth static-username=admin
    juju config dex-auth static-password=admin

Access the dashboard
~~~~~~~~~~~~~~~~~~~~

To check the IP address associated with your deployment, run the following command: 

.. code-block:: bash

    microk8s kubectl -n kubeflow get svc istio-ingressgateway-workload -o jsonpath='{.status.loadBalancer.ingress[0].ip}'

.. note::
    You should see an output like this: ``10.64.140.43``, which is the default IP address used in the MicroK8s configuration. 
    If the output shows a different IP, use that IP for the rest of this tutorial.

To access your deployment, open a browser and visit the dashboard IP. 
You should see the login page where you need to enter the credentials previously set up.

.. note::
    Enter the username in the "Email Address" field.

You should now see the welcome page:

.. image:: https://assets.ubuntu.com/v1/d6ce2408-Screenshot+from+2022-01-18+16-25-57.png
   :alt: Kubeflow welcome page prompting the user to set up a namespace.

Get started by clicking on ``Start Setup``. 
Next, create a namespace for keeping all files and settings within a single location: 

.. image:: https://assets.ubuntu.com/v1/24efd474-Screenshot+from+2022-01-18+16-31-06.png
   :alt: Kubeflow setup page with a namespace name entered.

Click on ``Finish`` to display the dashboard: 

.. image:: https://assets.ubuntu.com/v1/74a2c053-screen.png
   :alt: Kubeflow central dashboard after namespace setup.

Next steps
----------

* Once deployed, :ref:`build your first ML model on Kubeflow <build_your_first_ml_model>`.
* To learn about common tasks and use cases, see :ref:`how-to guides <index_how_to>`.
* To learn about the advantages of using CKF over upstream Kubeflow, see :ref:`Charmed vs upstream Kubeflow <charmed_vs_upstream>`.
