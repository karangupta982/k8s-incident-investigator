# Kubernetes Incident Investigator --- User Guide

This guide walks you through running Kubernetes Incident Investigator
locally, creating a controlled Kubernetes failure, and inspecting the
diagnosis it produces.

You do **not** need a cloud account or a remote Kubernetes cluster. The
walkthrough uses [Kind](https://kind.sigs.k8s.io/) to run a local
Kubernetes cluster inside Docker.

> **Safety:** Run these steps on a disposable local Kind cluster, not on
> a production or shared Kubernetes cluster. The demo intentionally
> creates a workload that repeatedly exceeds its memory limit.

## What you will do

1.  Install the local tools required by the project.
2.  Clone this repository.
3.  Create a Kind cluster and deploy the Incident Investigator
    controller.
4.  Deploy an application that intentionally gets OOM-killed.
5.  Inspect the generated `IncidentReport`.
6.  Remove the demo resources and cluster.

## 1. Prerequisites

Install the following tools before continuing:

  ----------------------------------------------------------------------------
  Tool                    Why it is needed        Verify installation
  ----------------------- ----------------------- ----------------------------
  Docker Desktop / Docker Runs the Kind           `docker version`
  Engine                  Kubernetes nodes and    
                          builds the controller   
                          image                   

  Kind                    Creates the local       `kind version`
                          Kubernetes cluster      

  kubectl                 Interacts with the      `kubectl version --client`
                          cluster                 

  Go 1.23+                Required by the project `go version`
                          build                   

  Make                    Runs the project's      `make --version`
                          build targets           

  Git                     Clones the repository   `git --version`
  ----------------------------------------------------------------------------

Make sure Docker is running before you create the cluster.

### macOS installation

If you use Homebrew:

``` bash
brew install kind kubectl go make
```

Install and start [Docker Desktop for
Mac](https://docs.docker.com/desktop/setup/install/mac-install/)
separately.

### Linux installation

Install Docker Engine, Kind, kubectl, Go 1.23+, Make, and Git using the
official instructions for your distribution:

-   [Docker Engine](https://docs.docker.com/engine/install/)
-   [Kind](https://kind.sigs.k8s.io/docs/user/quick-start/#installation)
-   [kubectl](https://kubernetes.io/docs/tasks/tools/)
-   [Go](https://go.dev/doc/install)

> The commands below use a Bash-compatible terminal. On Windows, use
> WSL2 with Docker Desktop integration enabled.

## 2. Clone the repository

``` bash
git clone https://github.com/karangupta982/k8s-incident-investigator.git
cd k8s-incident-investigator
```

Confirm that you are in the repository root:

``` bash
ls
```

You should see project files and directories such as `go.mod`,
`Makefile`, `config/`, and `deploy/`.

## 3. Create the local Kubernetes cluster and install the controller

Run the setup script from the repository root:

``` bash
chmod +x deploy/kind/*.sh
./deploy/kind/setup.sh
```

The script performs the local installation:

1.  Creates a Kind cluster named `incident-investigator` (or reuses it
    if it already exists).
2.  Builds the controller Docker image.
3.  Loads that image into the Kind cluster.
4.  Installs the `IncidentReport` CustomResourceDefinition (CRD).
5.  Creates the system namespace.
6.  Applies the controller's service account and RBAC resources.
7.  Deploys the controller manager and waits for it to become ready.

The first run can take a few minutes because Docker must build the
controller image and Kind must create the Kubernetes node.

### Verify the cluster

``` bash
kubectl config current-context
kubectl get nodes
```

The current context should be:

``` text
kind-incident-investigator
```

The node should eventually show `Ready`.

### Verify the controller

``` bash
kubectl get pods -n incident-investigator-system
kubectl get deployment controller-manager -n incident-investigator-system
```

The controller Pod should be `Running` and ready, and the Deployment
should report one available replica.

### Verify the custom resource

``` bash
kubectl get crd incidentreports.investigation.k8s.io
```

If the CRD exists, Kubernetes knows the `IncidentReport` resource type
used by the controller.

Do not continue to the scenario until the controller is ready and the
CRD is installed.

## 4. Run the OOMKilled scenario

The OOMKilled scenario deploys a small stress-test container with:

-   A memory limit of `64Mi`.
-   A stress process configured to allocate approximately `200MB`.

The container exceeds its configured memory limit. Kubernetes records
the termination reason as `OOMKilled`, and the Incident Investigator
should detect the failure and create an `IncidentReport`.

### Important: check the scenario manifest

Before applying the scenario, open:

``` text
deploy/kind/scenarios/oom-killed/deployment.yaml
```

The container must explicitly run the `stress` executable. Its container
definition must include:

``` yaml
command: ["stress"]
args: ["--vm", "1", "--vm-bytes", "200M", "--vm-hang", "0"]
```

If `command: ["stress"]` is missing, the container runtime may try to
execute `--vm` as the command and the intended OOM test will not run.
Make sure this correction is present in the repository version you
cloned.

### Deploy the scenario

``` bash
kubectl apply -f deploy/kind/scenarios/oom-killed/namespace.yaml
kubectl apply -f deploy/kind/scenarios/oom-killed/deployment.yaml
```

Watch the Pod:

``` bash
kubectl get pods -n demo-oom-killed -w
```

You should see the Pod start, get OOM-killed, and restart. Depending on
timing, the displayed status may alternate between `Running`,
`CrashLoopBackOff`, and other transient states.

Press `Ctrl+C` to stop watching. This does not stop or delete the
workload.

## 5. Verify that Kubernetes observed an OOM kill

List the Pod:

``` bash
kubectl get pods -n demo-oom-killed
```

Inspect its details:

``` bash
kubectl describe pods -n demo-oom-killed
```

Look for these details in the container status:

-   `Reason: OOMKilled` (often shown under `Last State` after the
    container has restarted).
-   `Exit Code: 137`.
-   A memory limit of `64Mi`.
-   A restart count greater than zero.

`OOMKilled` is the important confirmation. Exit code `137` by itself is
not sufficient to prove an out-of-memory kill; use the termination
reason reported by Kubernetes.

## 6. Inspect the IncidentReport

List the reports created in the demo namespace:

``` bash
kubectl get incidentreports -n demo-oom-killed -o wide
```

You should find an active report for the `oom-crasher` Deployment.

Describe it:

``` bash
kubectl describe incidentreports -n demo-oom-killed
```

For this scenario, the expected diagnosis is broadly:

  Field        Expected result
  ------------ --------------------------------------------------
  Workload     `oom-crasher`
  Kind         `Deployment`
  Trigger      `OOMKilled`
  Phase        `Diagnosed`
  Cause        `Container exceeded its configured memory limit`
  Rule ID      `OOMMemoryLimit`
  Confidence   `High`

The report should also contain supporting evidence such as the container
termination reason, exit code, configured memory limit, and node
memory-pressure condition.

Exact report names, timestamps, Pod suffixes, and restart counts will
differ between runs.

### What does this result mean?

The controller detected the failing Pod, resolved its owning workload to
the Deployment, collected Kubernetes evidence, and evaluated its
diagnosis rules. In this test, the evidence supports a container-level
memory-limit failure.

This is a diagnosis demonstration. The stress workload is designed to
keep failing, so the incident may remain active. Do not interpret an
active report as a failed investigation.

## 7. Inspect the controller logs

To see the controller's activity:

``` bash
kubectl logs deployment/controller-manager \
  -n incident-investigator-system \
  --since=10m
```

To filter for useful investigation messages on macOS or Linux:

``` bash
kubectl logs deployment/controller-manager \
  -n incident-investigator-system \
  --since=10m | grep -iE 'oom|incident|diagnos|evidence|owner'
```

Look for messages indicating that the controller detected the OOM
trigger, resolved the workload owner, created or reused an
`IncidentReport`, collected evidence, and completed diagnosis.

Log wording can change between project versions.

## 8. Optional: run the guided demo script

The repository also includes a helper that deploys a scenario, waits for
an `IncidentReport`, prints the report and a short summary, and cleans
up the scenario namespace.

To keep the resources available for your own inspection, pass
`--no-cleanup`:

``` bash
./deploy/kind/demo.sh oom-killed --no-cleanup
```

Then inspect the report:

``` bash
kubectl get incidentreports -n demo-oom-killed -o wide
kubectl describe incidentreports -n demo-oom-killed
```

Without `--no-cleanup`, the demo script removes the scenario namespace
after it finishes.

## 9. Troubleshooting

### Docker is not running

Symptoms may include Docker daemon connection errors during Kind cluster
creation or image building.

-   Start Docker Desktop (macOS/Windows) or the Docker service (Linux).
-   Verify with `docker info`.
-   Retry the setup script.

### The controller Pod is not ready

Check:

``` bash
kubectl get pods -n incident-investigator-system
kubectl describe pods -n incident-investigator-system
kubectl logs deployment/controller-manager -n incident-investigator-system
```

Wait for image building and startup to finish. If the Pod is in
`ImagePullBackOff` or `ErrImagePull`, inspect the Pod events and confirm
that the setup script successfully loaded the local controller image
into Kind.

### `incidentreports` is an unknown resource

The CRD may not have been installed.

``` bash
kubectl get crd incidentreports.investigation.k8s.io
```

If it is missing, rerun:

``` bash
./deploy/kind/setup.sh
```

### The scenario Pod shows `exec: "--vm": executable file not found`

The OOM scenario manifest is missing the explicit executable command.
Confirm that the container definition contains:

``` yaml
command: ["stress"]
```

Then re-apply the manifest:

``` bash
kubectl apply -f deploy/kind/scenarios/oom-killed/deployment.yaml
```

### No IncidentReport appears

Check the workload and controller separately:

``` bash
kubectl get pods -n demo-oom-killed
kubectl describe pods -n demo-oom-killed
kubectl get incidentreports -A
kubectl logs deployment/controller-manager -n incident-investigator-system --since=10m
```

Confirm all of the following:

-   The controller Pod is ready.
-   The scenario Pod actually reached `OOMKilled`.
-   The `IncidentReport` CRD is installed.
-   The controller is watching the scenario namespace (the default
    configuration watches all namespaces).

Allow a short time for reconciliation after the failure occurs.

### The report exists but is still `Investigating`

The controller may still be collecting evidence or completing the
investigation. Check the report again:

``` bash
kubectl describe incidentreports -n demo-oom-killed
```

A transient delay is not automatically an error. If it remains stuck,
inspect the controller logs for errors.

## 10. Cleanup

Delete the demo namespace and its resources:

``` bash
kubectl delete namespace demo-oom-killed
```

Delete the local Kind cluster when you are finished:

``` bash
kind delete cluster --name incident-investigator
```

Deleting the cluster removes the local controller deployment, demo
workloads, and cluster data.

> If you installed the controller into a cluster that contains other
> workloads or belongs to someone else, do not delete that cluster. The
> commands above are intended for the dedicated local Kind cluster
> created by this guide.

## 11. Try the other scenarios

After the OOMKilled walkthrough works, you can explore the other
scenarios available in the repository:

-   `crash-loop`
-   `image-pull-backoff`
-   `mount-failure`
-   `scheduling-failure`
-   `readiness-probe-failure`

Run one scenario at a time:

``` bash
./deploy/kind/demo.sh crash-loop --no-cleanup
```

Replace `crash-loop` with another scenario name from the list. Inspect
its namespace and `IncidentReport` before cleaning it up.

To run all scenarios:

``` bash
./deploy/kind/demo.sh --all
```

The all-scenarios mode cleans up each scenario namespace by default.
Review the individual scenario manifests before running them, and use a
disposable local cluster.

------------------------------------------------------------------------

## Quick command reference

``` bash
# Clone
git clone https://github.com/karangupta982/k8s-incident-investigator.git
cd k8s-incident-investigator

# Install the controller on a local Kind cluster
chmod +x deploy/kind/*.sh
./deploy/kind/setup.sh

# Verify installation
kubectl get nodes
kubectl get pods -n incident-investigator-system
kubectl get crd incidentreports.investigation.k8s.io

# Deploy the OOMKilled scenario
kubectl apply -f deploy/kind/scenarios/oom-killed/namespace.yaml
kubectl apply -f deploy/kind/scenarios/oom-killed/deployment.yaml

# Inspect the failure and diagnosis
kubectl get pods -n demo-oom-killed
kubectl describe pods -n demo-oom-killed
kubectl get incidentreports -n demo-oom-killed -o wide
kubectl describe incidentreports -n demo-oom-killed

# Inspect controller logs
kubectl logs deployment/controller-manager -n incident-investigator-system --since=10m

# Clean up
kubectl delete namespace demo-oom-killed
kind delete cluster --name incident-investigator
```

## Expected outcome

At the end of this guide, you should have:

-   A local Kind cluster running the Incident Investigator controller.
-   A reproducible Pod-level OOM failure.
-   Kubernetes evidence confirming the container was `OOMKilled`.
-   An `IncidentReport` diagnosing the failure with the `OOMMemoryLimit`
    rule and high confidence.
