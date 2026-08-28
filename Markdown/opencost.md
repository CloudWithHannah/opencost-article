# Monitor Kubernetes Costs With OpenCost

Managing the cost of microservices with Kubernetes becomes more difficult as your application receives more user requests, workloads scale, and worker nodes are added to handle increased demand. Hidden costs such as cluster management fees, worker nodes, persistent volumes, attached disks, load balancers, and network traffic can quickly increase your bill. OpenCost makes it easier to track where these costs come from.

OpenCost is an open-source observability tool that provides fine-grained cost monitoring and allocation for Kubernetes clusters. It uses Kubernetes usage metrics from Prometheus to show how your cluster resources contribute to costs. You can filter cost data by date, namespace, cluster, workload, container, controller, pod, and node. This gives you a better understanding of your in-cluster resource costs and helps you identify expensive or underutilized workloads.

This guide walks you through deploying OpenCost on a Kubernetes cluster, configuring Prometheus as its metrics source, and reviewing cost data for namespaces, workloads, pods, and nodes. By the end of the guide, you have a working cost monitoring solution for Kubernetes.

## Prerequisites

Before you begin, make sure you have:

1. Beginner-level knowledge of Kubernetes and familiarity with monitoring concepts and Prometheus.
2. A fully provisioned [VPC network](https://docs.vultr.com/products/network/vpc-networks/provisioning) with network egress and ingress.
3. A fully deployed [Vultr Kubernetes Engine (VKE) cluster](https://docs.vultr.com/products/compute/kubernetes/provisioning) with at least two nodes.
4. [`kubectl`](https://docs.vultr.com/how-to-install-and-use-kubectl-to-manage-a-vke-cluster) installed and configured on the management server with access to the cluster.
5. Helm CLI installed and configured on the management server.
6. Sufficient permissions to create namespaces, deployments, services, and other Kubernetes resources in the cluster.

## Install and Configure Prometheus

Install Prometheus in a dedicated namespace using the `kube-prometheus-stack` Helm chart. Prometheus provides the metrics and usage data from your workloads that OpenCost uses to calculate associated costs.

1. Create a dedicated namespace for Prometheus:

   ```console
   $ kubectl create namespace prometheus
   ```

2. Verify the namespace:

   ```console
   $ kubectl get namespaces
   ```

3. Install `kube-prometheus-stack` using Helm:

   ```console
   $ helm install prometheus oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack \
       --namespace prometheus
   ```

4. Verify that the Prometheus pods are running:

   ```console
   $ kubectl get pods -n prometheus
   ```

5. Verify the Prometheus services:

   ```console
   $ kubectl get svc -n prometheus
   ```

   The output lists the services created by the `kube-prometheus-stack` installation. The `prometheus-kube-prometheus-prometheus` service provides the endpoint that OpenCost uses to access Prometheus metrics.
   ![Prometheus services running in the prometheus namespace](prometheus-services-running.png)

6. Port-forward the Prometheus service to your local machine:

   ```console
   $ kubectl port-forward -n prometheus svc/prometheus-kube-prometheus-prometheus 9090:9090
   ```

7. Open `http://localhost:9090` in your browser and use the Prometheus query interface to verify that metrics are available.

## Install OpenCost Using Helm

Install OpenCost in a dedicated namespace and configure it to use the existing Prometheus instance. This allows OpenCost to use the Kubernetes usage metrics collected by Prometheus.

1. Create a namespace for OpenCost:

   ```console
   $ kubectl create namespace opencost
   ```

2. Add the OpenCost Helm repository:

   ```console
   $ helm repo add opencost https://opencost.github.io/opencost-helm-chart
   ```

3. Update your Helm repositories:

   ```console
   $ helm repo update
   ```

4. Install OpenCost in the `opencost` namespace and configure it to use the existing Prometheus instance:

   ```console
   $ helm install opencost opencost/opencost \
       --namespace opencost \
       --set opencost.prometheus.internal.enabled=false \
       --set opencost.prometheus.external.enabled=true \
       --set opencost.prometheus.external.url=http://prometheus-kube-prometheus-prometheus.prometheus.svc.cluster.local:9090
   ```

   The command performs the following actions:

   * Installs the OpenCost chart with `opencost` as the release name.
   * Installs OpenCost in the `opencost` namespace.
   * Disables the internal Prometheus instance so OpenCost does not attempt to use its bundled Prometheus.
   * Enables the external Prometheus configuration.
   * Specifies the internal Kubernetes URL of the Prometheus service that OpenCost connects to.

   The output confirms that Helm successfully installs the OpenCost chart and creates the `opencost` release in the `opencost` namespace.
   ![Successful OpenCost Helm installation](opencost-deployed.png)

5. Verify that the OpenCost pods are running:

   ```console
   $ kubectl get pods -n opencost
   ```

   Wait for the OpenCost pods to reach the `Running` state.

### Troubleshoot the `EOF` Error When Adding the Repository

If `helm repo add` fails with an error similar to the following, download the OpenCost Helm chart directly and install it locally:

```text
Error: looks like "https://opencost.github.io/opencost-helm-chart"
is not a valid chart repository or cannot be reached:
Get ".../index.yaml": EOF
```

1. Download the chart directly:

   ```console
   $ curl -L -o /tmp/opencost.tgz \
       https://github.com/opencost/opencost-helm-chart/releases/download/opencost-2.5.30/opencost-2.5.30.tgz
   ```

2. Install the downloaded chart and configure it to use Prometheus:

   ```console
   $ helm install opencost /tmp/opencost.tgz \
       --namespace opencost \
       --set opencost.prometheus.internal.enabled=false \
       --set opencost.prometheus.external.enabled=true \
       --set opencost.prometheus.external.url=http://prometheus-kube-prometheus-prometheus.prometheus.svc.cluster.local:9090
   ```

   This method bypasses the Helm repository and installs OpenCost directly from the downloaded chart archive.

## Deploy a Sample Kubernetes Application

Deploy a sample application to generate workload data for OpenCost to monitor. Leave the application running for a few hours as a controlled experiment so Prometheus can collect resource usage metrics and OpenCost can use that data to calculate costs.

1. Clone the sample application repository:

   ```console
   $ git clone https://github.com/digitalocean/kubernetes-sample-apps.git
   ```

2. Navigate to the Emojivoto directory:

   ```console
   $ cd kubernetes-sample-apps/emojivoto-example
   ```

3. Deploy Emojivoto with Kustomize:

   ```console
   $ kubectl apply -k kustomize/
   ```

   The application creates four deployments: `emoji`, `vote-bot`, `voting`, and `web`. If it runs successfully, you should see this output:
   ![Emojivoto resources created in the Kubernetes cluster](emojivoto-deployed.png)

4. Verify that the application pods are running:

   ```console
   $ kubectl get pods -n emojivoto
   ```

   Wait for the application pods to reach the `Running` state.

5. Verify the application services:

   ```console
   $ kubectl get svc -n emojivoto
   ```

6. Port-forward the web service to your local machine:

   ```console
   $ kubectl port-forward service/web-svc -n emojivoto 8080:80
   ```

7. Open the application in your browser at `http://localhost:8080`.

## Review Cost Data in the OpenCost Dashboard

Leave the sample application running for a few hours as a controlled experiment before reviewing the OpenCost dashboard. This gives Prometheus time to collect resource usage metrics that OpenCost can use to calculate and display costs.

1. Port-forward the OpenCost UI and API to your local machine:

   ```console
   $ kubectl port-forward -n opencost service/opencost 9003:9003 9090:9090
   ```

2. Open the OpenCost UI at `http://localhost:9090`.

   The OpenCost dashboard displays an overview of the costs generated by your Kubernetes cluster. You can see the total cluster cost for the selected period and a breakdown of costs across your cluster's namespaces.

3. Use the dashboard to explore the cost of the sample application.

   Start with the **Namespace** view, then select the namespace containing your application to see how its costs are distributed.

   The cost allocation views provide different levels of detail:

   | Cost Allocation | What It Shows                              | Why It Is Useful                                           |
   | --------------- | ------------------------------------------ | ---------------------------------------------------------- |
   | Namespace       | Estimated cost allocated to each namespace | Identify which namespaces account for the most cost.       |
   | Workload        | Cost associated with individual workloads  | Find which applications consume the most resources.        |
   | Pod             | Estimated cost of individual pods          | Examine the resource consumption of specific pods.         |
   | Node            | Cost associated with cluster nodes         | See how infrastructure costs are distributed across nodes. |

4. Use the **Show Options** menu to organize and filter the cost data.

   ![OpenCost Show Options menu displaying cost allocation options](emojivoto-show-options.png)

   The **Show Options** menu lets you change the cost allocation dimensions to view costs by namespace, cluster, controller, pod, container, and other available dimensions. Use these options to move from the overall cluster cost to the specific resources contributing to it.

   You can also change the time range to examine costs over different periods, including hourly and daily views.

5. Select the `emojivoto` namespace to examine its allocated cost.

   ![OpenCost showing the cost allocated to the emojivoto namespace](select-emojivoto.png)

   The dashboard displays the estimated cost associated with the `emojivoto` namespace for the selected period. You can use this view to understand how much of the cluster's cost is allocated to the sample application.

6. Examine the application's resource usage to understand what contributes to its cost.

   ![OpenCost displaying resource usage information for the sample application](cpu-opencost.png)

   OpenCost displays resource usage information alongside cost data. CPU usage can help you identify workloads that consume more compute resources than expected.

7. Check the current CPU and memory usage of the application pods:

   ```console
   $ kubectl top pods -n emojivoto
   ```

   The output provides the current CPU and memory usage for each pod in the `emojivoto` namespace. Use this information to compare actual resource consumption with the resources configured for each workload.

## Optimize the Sample Application to Reduce Costs

Use the resource usage data from the previous section to establish a baseline for the sample application. You can then adjust its resource configuration and compare the results to demonstrate how right-sizing can help reduce unnecessary resource allocation.

### Inspect the Application's Resource Configuration

Start by reviewing the deployments running in the `emojivoto` namespace.

1. List the deployments:

   ```console
   $ kubectl get deployments -n emojivoto
   ```

2. Inspect the deployment you want to optimize:

   ```console
   $ kubectl describe deployment <deployment-name> -n emojivoto
   ```

   Look for the CPU and memory requests and limits configured for the containers.

   You should see the CPU request under `Requests`, similar to:

   ```text
   Requests:
     cpu: 100m
   ```

   Run the same command for the other deployments, such as `emoji`, `vote-bot`, and `voting`, to review their resource configurations.

### Compare Resource Requests With Current Usage

Compare the configured resource requests with the application's current resource consumption.

1. Check the CPU and memory usage of the application pods:

   ```console
   $ kubectl top pods -n emojivoto
   ```

   The output looks similar to:

   ```text
   NAME                           CPU(cores)   MEMORY(bytes)
   emoji-58df654f6b-42d8h         2m           7Mi
   vote-bot-6db76cf465-xsp42      4m           7Mi
   voting-5dcc8f48bf-bm7pb        2m           8Mi
   web-7887f96f9f-lmrv4           4m           7Mi
   ```

   In this example, the `web` pod uses `4m` of CPU while its deployment requests `100m`. This means that the workload is using less CPU than it has requested.

   > [!NOTE]
   > Avoid reducing resource requests below the amount the application needs to run reliably. The goal is to right-size the workload based on its actual requirements, not to assign the smallest possible values.

### Adjust the Resource Configuration

Reduce the CPU request for the `web` deployment based on the usage observed in the previous step.

1. Edit the `web` deployment:

   ```console
   $ kubectl edit deployment web -n emojivoto
   ```

2. Find the existing CPU request:

   ```yaml
   resources:
     requests:
       cpu: 100m
   ```

3. Change the CPU request to `50m`:

   ```yaml
   resources:
     requests:
       cpu: 50m
   ```

4. Save and exit the editor.

   Kubernetes updates the deployment and creates a new pod with the updated configuration.

5. Verify that the new pod is running:

   ```console
   $ kubectl get pods -n emojivoto
   ```

   Confirm that the updated pod reaches the `Running` state.

### Check the Application After the Change

Check the application's resource usage again after updating the deployment.

1. Run:

   ```console
   $ kubectl top pods -n emojivoto
   ```

2. Confirm that the application remains available and that the pods continue running normally. Leave the application running for a while so Prometheus can collect new usage data.

3. Return to the OpenCost dashboard and review the cost data using the same cost allocation views from the previous section.

   > [!NOTE]
   > For production workloads, test your resource changes carefully and monitor application performance before applying similar adjustments.

## Clean Up the Resources

Remove the resources you created for this guide after reviewing the cost data.

1. Delete the sample application:

   ```console
   $ kubectl delete -k kustomize/
   ```

2. Uninstall OpenCost:

   ```console
   $ helm uninstall opencost -n opencost
   ```

3. Uninstall Prometheus:

   ```console
   $ helm uninstall prometheus -n prometheus
   ```

4. Delete the OpenCost and Prometheus namespaces:

   ```console
   $ kubectl delete namespace opencost
   $ kubectl delete namespace prometheus
   ```

5. If you created the Vultr Kubernetes Engine (VKE) cluster specifically for this guide, delete the cluster after completing the guide. Refer to the [VKE cluster deletion guide](https://docs.vultr.com/products/compute/kubernetes/management/delete) for instructions.

## Conclusion

You deployed a sample application on Kubernetes, installed Prometheus and OpenCost, and used the OpenCost dashboard to review and analyze your cluster costs. You also compared actual resource usage with configured resource requests and adjusted the application's CPU request to demonstrate how right-sizing can help optimize resource allocation.

For more advanced cost monitoring, allocation, and configuration options, refer to the [official OpenCost documentation](https://opencost.io/docs/).
