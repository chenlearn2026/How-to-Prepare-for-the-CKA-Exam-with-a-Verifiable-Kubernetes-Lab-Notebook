# How-to-Prepare-for-the-CKA-Exam-with-a-Verifiable-Kubernetes-Lab-Notebook
A Pod can be healthy and still be the wrong answer. If it runs in the default namespace when the task asks for my-website, a green status column tells you very little. A lab notebook earns its keep when it catches mistakes like that before you move on.

For a first pass through CertQueen [CKA exam questions](https://www.certqueen.com/CKA.html), keep a notebook with three columns: requested state, command or manifest, and an independent check.

## Make a row for each requested outcome

The Certified Kubernetes Administrator assessment is a two-hour, online proctored command-line exam. The achievement recognizes practical cluster administration. These practice tasks use the names and paths supplied in the exercises; check the assigned context and namespace when working in your own lab.

## First practice task

> Create a pod as follows:
> Name: mongo
> Using Image: mongo
> In a new Kubernetes namespace named: my-website

**Solution and verification.** Create the my-website namespace, then create the mongo Pod there using the mongo image. Inspect the Pod by name in that namespace and check its declared image. A matching object in a different namespace has a different identity.

Selected commands for this exercise:

```sh
kubectl create namespace my-website
kubectl run mongo -n my-website --image=mongo
kubectl get pod mongo -n my-website -o wide
```

### A dry run for the examiner you cannot see

Imagine handing your two finished tasks to a colleague who has never seen your terminal. Give them only the namespace name and the path to the inventory. Can they verify both results? They should be able to identify the image in the Pod specification and open a YAML list whose items carry their namespaces. If you have to narrate shell history to make the result convincing, improve the artifact. For practice, also inspect what happens to the list when a namespace contains no Pods. The absence of a row is a property of the inventory, not proof that the namespace itself is missing.

## Second practice task

> Get list of all pods in all namespaces and write it to file “/opt/pods-list.yaml”

**Solution and verification.** Request Pods across all namespaces and serialize the list as YAML. Redirect that output to the specified path. A .yaml suffix alone does not turn kubectl’s ordinary table into structured data.

Selected commands for this exercise:

```sh
kubectl get pods -A -o yaml > /opt/pods-list.yaml
kubectl get pod mongo -n my-website -o jsonpath='{.spec.containers[0].image}'
```

### Build a time budget from observed work

Time one fresh attempt and split it into reading, execution and verification. Which part took longest? A slow first attempt can be productive if it reveals that you repeatedly searched for the syntax of a familiar operation. Keep a small reference to that operation and retest the next day with different names. Two weeks later, the more valuable entry will be the one that records how to decide whether you succeeded.

## Build the rest of your study map

Allocate practice across troubleshooting (30%), cluster architecture, installation and configuration (25%), services and networking (20%), workloads and scheduling (15%), and storage (10%). Use the first two tasks as a baseline. Then add a failed Service, a volume claim and a rollout whose progress you can observe. For every entry, save a check that would fail if your solution were subtly wrong.

## Review the other domains without losing the thread

Use a separate page for administrative tasks that do not begin with a Pod. For cluster architecture, follow a kubeadm installation or upgrade in a disposable environment and record which node owns each step. Add a second entry for role-based access: record the identity, namespace, resource and permitted operation. Those four fields give you a meaningful check of whether a grant is correctly scoped. For networking, draw a line from a client through a Service to its ready backends. For storage, record the claim and the volume that actually bound to it.

Reserve one session for changing the conditions. Replace the initial namespace with a new one, change a selector, or remove the label that made a workload discoverable. Before looking at the result, predict which previous checks will still succeed. The Pod might remain ready even though the Service loses its backend. A claim can retain its name while its binding status changes. This kind of controlled variation makes the notebook useful after the exam: you are building a set of observations that distinguish working systems from systems that only look familiar.
