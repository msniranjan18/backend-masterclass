# Controllers/Operators
**Complete Guide to Building a Kubernetes Operator & CRD from Scratch in Go**

## Table of Contents

1. **Part I: How Kubernetes Operators & CRDs Work Internally**

   * **Chapter 1: What Is an Operator? (The Thermostat Analogy & Control Loop)**

   * **Chapter 2: How Custom Resource Definitions (CRDs) Extend the Kubernetes API**

   * **Chapter 3: Deep Internals — `GroupVersionKind` (GVK), `Scheme`, `RESTMapper` & Subresources (`/status`)**

   * **Chapter 4: Ownership, Garbage Collection (`OwnerReferences`) & Safe Cleanup (`Finalizers`)**

2. **Part II: Building an Operator From Scratch in Go (Step-by-Step)**

   * **Chapter 5: Step 1 — Designing the Custom Resource API (`types.go`) & `DeepCopy` Rules**

   * **Chapter 6: Step 2 — Registering Your API into Kubernetes (`register.go` & `Scheme`)**

   * **Chapter 7: Step 3 — Defining the CRD Manifest (OpenAPI v3 Validation, Print Columns & `/status` Subresource)**

   * **Chapter 8: Step 4 — Building the Custom Client, Informer & Indexer**

   * **Chapter 9: Step 5 — Writing the Production Reconciliation Loop (Finalizers, Child Resources & Status Patching)**

3. **Part III: Production Hardening & Modern Frameworks**

   * **Chapter 10: Handling Optimistic Concurrency (`409 Conflict`), `Generation` vs. `ObservedGeneration`, and Leader Election**

   * **Chapter 11: From Scratch (`client-go`) vs. `controller-runtime` / Kubebuilder (How They Map Together)**

# Part I: How Kubernetes Operators & CRDs Work Internally

## Chapter 1: What Is an Operator? (The Thermostat Analogy)

Before writing a single line of code, let's understand what a Kubernetes **Controller** (and an **Operator**) actually is.

Think of a **home thermostat**:

1. You set the **Desired State** on the dial: *"Keep the room at 22°C."*

2. A thermometer continuously measures the **Actual State**: *"The room is currently 19°C."*

3. Because `Actual != Desired`, the thermostat turns on the heater. Once the room reaches 22°C, it turns the heater off. If someone opens a window and the temperature drops again, it automatically reacts.

**A Kubernetes Controller is that exact thermostat loop for your infrastructure:**

* **Desired State (`spec`):** What the user asks for in YAML (e.g., *"I want a Redis cluster with 3 replicas and 2GB RAM"*).

* **Actual State (`status` + real world):** What currently exists in the cluster (e.g., *"Currently only 1 Pod exists"*).

* **Reconciliation Loop (`Reconcile`):** A continuous function that compares `Desired` vs. `Actual` and takes one step to bring `Actual` closer to `Desired`.

**What makes an "Operator" different from a "Controller"?**
Technically, they are the exact same software pattern! People use the word **Operator** when a Controller manages a **Custom Resource Definition (CRD)** and encodes human operational knowledge—such as taking database backups, running schema migrations, or safely upgrading stateful nodes one by one.

## Chapter 2: How CRDs Extend the Kubernetes API

Out of the box, Kubernetes knows about `Pods`, `Deployments`, and `Services`. It has no idea what a `RedisCluster` or `PostgresBackup` is.

When you apply a **CustomResourceDefinition (CRD)** YAML to your cluster:

1. **`kube-apiserver` dynamically creates a brand-new REST HTTP endpoint** inside itself (for example: `/apis/databases.acme.io/v1alpha1/namespaces/{ns}/redisclusters`).

2. **`etcd` starts storing your custom YAML objects** alongside built-in Pods and Deployments.

3. **`kubectl` automatically works** with your new type (`kubectl get redisclusters`, `kubectl describe`, `kubectl delete`, RBAC permissions, and audit logs all work immediately without modifying Kubernetes core binaries!).

> **Important Mental Separation:**
> Creating a **CRD** only teaches Kubernetes how to *store and validate* your YAML data. Without a running **Controller (your Go binary)** watching that CRD, creating a `RedisCluster` YAML does nothing at all—just like setting a thermostat dial when the heater is unplugged.

## Chapter 3: Deep Internals — GVK, `Scheme`, and the `/status` Subresource

To build an operator from scratch in Go without magic hiding how things work, you must understand three core internal concepts:

### 3.1 `Group`, `Version`, `Kind` (GVK) vs. `Resource` (GVR)

Every object in Kubernetes is uniquely identified by **GVK**:

* **Group (`databases.acme.io`):** Prevents naming collisions between different teams or vendors.

* **Version (`v1alpha1`, `v1beta1`, `v1`):** Lets you evolve your schema safely over time.

* **Kind (`RedisCluster`):** The CamelCase Go struct name used in YAML `kind: RedisCluster`.

* **Resource (`redisclusters`):** The lowercase plural word used in REST URLs (`/apis/databases.acme.io/v1alpha1/redisclusters`).

### 3.2 What Is the `runtime.Scheme`?

When `kube-apiserver` sends raw JSON bytes over the network (`{"apiVersion": "databases.acme.io/v1alpha1", "kind": "RedisCluster", ...}`), how does your Go program know *which Go struct* to unmarshal those bytes into?

The **`runtime.Scheme`** is simply a **lookup dictionary (registry)** inside your Go binary that maps:

* `GVK ("databases.acme.io/v1alpha1", "RedisCluster")` $\longleftrightarrow$ `Go Type (&RedisCluster{})`

If you forget to register your struct in the `Scheme`, `client-go` will throw an error: `no kind is registered for the type v1alpha1.RedisCluster`.

### 3.3 Why the `/status` Subresource Is Mandatory in Production

Every well-designed CRD splits its fields into two top-level blocks:

* **`spec`:** Written by the **User** (Desired State).

* **`status`:** Written by the **Controller** (Observed State).

When you enable `subresources: status: {}` in your CRD:

1. Kubernetes exposes two separate HTTP endpoints:

   * `PUT /apis/.../redisclusters/my-redis` (updates `spec`, **ignores** any changes to `status`).

   * `PUT /apis/.../redisclusters/my-redis/status` (updates `status`, **ignores** any changes to `spec`).

2. **Why this matters:**

   * **Security (RBAC):** Developers can be given permission to edit `spec`, while only your Operator's ServiceAccount has permission to edit `/status`.

   * **Preventing Infinite Loops:** Every time `spec` changes, Kubernetes increments `metadata.generation` (`1` $\rightarrow$ `2`). When your Operator updates `/status`, Kubernetes **does NOT increment `metadata.generation`**. This lets your controller easily distinguish between *"a user edited the spec"* vs. *"I just updated my own status."*

## Chapter 4: `OwnerReferences` & `Finalizers` (Lifecycle Management)

### 4.1 `OwnerReferences` (Automatic Child Cleanup)

Suppose your `RedisCluster` operator creates a `Deployment` and a `Service` for every `RedisCluster`. What happens when a user runs `kubectl delete rediscluster my-redis`?

If you attach an **`OwnerReference`** pointing to `my-redis` on the `Deployment` and `Service`:

* Kubernetes's built-in **Garbage Collector** automatically deletes the child `Deployment` and `Service` when the parent `RedisCluster` is deleted!

* Even better: in your Informer setup, watching child `Deployments` and mapping their `OwnerReference` back to the parent `RedisCluster` means if someone manually deletes or breaks a child `Deployment`, your Operator wakes up immediately and recreates it!

### 4.2 `Finalizers` (Running Cleanup Logic *Before* Deletion Completes)

`OwnerReferences` only clean up objects *inside* the same Kubernetes namespace. What if your Operator created an **AWS S3 bucket**, a **DNS record**, or a **Stripe subscription** outside Kubernetes?

If a user deletes the Custom Resource, Kubernetes deletes it from `etcd` immediately—and your Operator might miss the delete event if it was restarting!

**Finalizers solve this cleanly:**

1. A `Finalizer` is just a string tag added to `metadata.finalizers` (e.g., `"databases.acme.io/cleanup-s3"`).

2. When a user runs `kubectl delete rediscluster my-redis`, **Kubernetes refuses to delete the object from `etcd` while `metadata.finalizers` is non-empty!** Instead, Kubernetes sets `metadata.deletionTimestamp` to the current time and leaves the object visible.

3. Your Operator sees `deletionTimestamp != nil`, deletes the external AWS S3 bucket, removes `"databases.acme.io/cleanup-s3"` from `metadata.finalizers`, and updates the object.

4. Once `metadata.finalizers` becomes empty, Kubernetes immediately deletes the object from `etcd`.

# Part II: Building an Operator From Scratch in Go

Let's build a complete, working **`AppDeployment` Operator** from scratch using pure `client-go` (no hidden framework magic) so you can see every single moving piece clearly.

**What our Operator will do:**

* Watch a custom resource called `AppDeployment` (`apps.acme.io/v1alpha1`) containing `image` and `replicas`.

* Automatically create and maintain a real Kubernetes `Deployment` matching `spec.image` and `spec.replicas`.

* Attach an `OwnerReference` so deleting `AppDeployment` automatically cleans up the `Deployment`.

* Use a `Finalizer` to run pre-deletion cleanup logic.

* Update `AppDeployment.status` (`availableReplicas`, `phase`, `observedGeneration`) via the `/status` subresource.

## Chapter 5: Step 1 — Designing the Custom Resource API (`types.go`)

Every Kubernetes API struct must satisfy `runtime.Object` (which requires `GetObjectKind()` and `DeepCopyObject()`).

```
// pkg/apis/apps/v1alpha1/types.go
package v1alpha1

import (
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/runtime"
)

// AppDeploymentSpec defines the desired state set by the user.
type AppDeploymentSpec struct {
	Image    string `json:"image"`
	Replicas int32  `json:"replicas"`
}

// AppDeploymentStatus defines the observed state written by our operator.
type AppDeploymentStatus struct {
	ObservedGeneration int64              `json:"observedGeneration,omitempty"`
	AvailableReplicas  int32              `json:"availableReplicas"`
	Phase              string             `json:"phase,omitempty"` // e.g., "Progressing", "Ready"
	Conditions         []metav1.Condition `json:"conditions,omitempty"`
}

// AppDeployment is the root Custom Resource struct.
// +k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object
type AppDeployment struct {
	metav1.TypeMeta   `json:",inline"`
	metav1.ObjectMeta `json:"metadata,omitempty"`

	Spec   AppDeploymentSpec   `json:"spec,omitempty"`
	Status AppDeploymentStatus `json:"status,omitempty"`
}

// AppDeploymentList holds a list of AppDeployment items (required for LIST calls).
// +k8s:deepcopy-gen:interfaces=k8s.io/apimachinery/pkg/runtime.Object
type AppDeploymentList struct {
	metav1.TypeMeta `json:",inline"`
	metav1.ListMeta `json:"metadata,omitempty"`
	Items           []AppDeployment `json:"items"`
}

// DeepCopyObject implements runtime.Object (usually generated via controller-gen,
// written explicitly here so you see exactly what it does!).
func (in *AppDeployment) DeepCopyObject() runtime.Object {
	if in == nil {
		return nil
	}
	out := new(AppDeployment)
	in.DeepCopyInto(out)
	return out
}

func (in *AppDeployment) DeepCopyInto(out *AppDeployment) {
	*out = *in
	out.TypeMeta = in.TypeMeta
	in.ObjectMeta.DeepCopyInto(&out.ObjectMeta)
	out.Spec = in.Spec
	out.Status = in.Status
	if in.Status.Conditions != nil {
		out.Status.Conditions = make([]metav1.Condition, len(in.Status.Conditions))
		for i := range in.Status.Conditions {
			in.Status.Conditions[i].DeepCopyInto(&out.Status.Conditions[i])
		}
	}
}

func (in *AppDeploymentList) DeepCopyObject() runtime.Object {
	if in == nil {
		return nil
	}
	out := new(AppDeploymentList)
	*out = *in
	out.TypeMeta = in.TypeMeta
	in.ListMeta.DeepCopyInto(&out.ListMeta)
	if in.Items != nil {
		out.Items = make([]AppDeployment, len(in.Items))
		for i := range in.Items {
			in.Items[i].DeepCopyInto(&out.Items[i])
		}
	}
	return out
}


```

## Chapter 6: Step 2 — Registering Your API into Kubernetes (`register.go`)

Next, we define our `GroupVersion` (`apps.acme.io/v1alpha1`) and provide `AddToScheme` so `client-go` knows how to serialize and deserialize `AppDeployment` and `AppDeploymentList`.

```
// pkg/apis/apps/v1alpha1/register.go
package v1alpha1

import (
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/runtime"
	"k8s.io/apimachinery/pkg/runtime/schema"
)

const (
	GroupName = "apps.acme.io"
	Version   = "v1alpha1"
)

// SchemeGroupVersion identifies this API group and version.
var SchemeGroupVersion = schema.GroupVersion{
	Group:   GroupName,
	Version: Version,
}

// Resource takes an unqualified resource and returns a Group qualified GroupResource.
func Resource(resource string) schema.GroupResource {
	return SchemeGroupVersion.WithResource(resource).GroupResource()
}

var (
	SchemeBuilder = runtime.NewSchemeBuilder(addKnownTypes)
	AddToScheme   = SchemeBuilder.AddToScheme
)

// addKnownTypes registers our custom Go structs with the Kubernetes runtime Scheme.
func addKnownTypes(scheme *runtime.Scheme) error {
	scheme.AddKnownTypes(
		SchemeGroupVersion,
		&AppDeployment{},
		&AppDeploymentList{},
	)
	// Register standard metav1 options (ListOptions, DeleteOptions, WatchEvents) for this GroupVersion
	metav1.AddToGroupVersion(scheme, SchemeGroupVersion)
	return nil
}


```

## Chapter 7: Step 3 — Defining the CRD Manifest (Validation, Subresources & Print Columns)

Before running our Go operator, we apply this CRD YAML (`kubectl apply -f crd.yaml`). Notice three production features built directly into the CRD:

1. **OpenAPI v3 Validation:** `kube-apiserver` rejects invalid `replicas` (`< 1` or `> 50`) or empty `image` fields *before* our Go code ever sees them.

2. **`subresources.status`:** Separates `spec` updates from `status` updates.

3. **`additionalPrinterColumns`:** Customizes what `kubectl get appdeployments` displays in the terminal!

```
# deploy/crd.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  # Name MUST follow <plural>.<group>
  name: appdeployments.apps.acme.io
spec:
  group: apps.acme.io
  names:
    kind: AppDeployment
    listKind: AppDeploymentList
    plural: appdeployments
    singular: appdeployment
    shortNames:
      - appdep
  scope: Namespaced
  versions:
    - name: v1alpha1
      served: true
      storage: true
      # Enable separate /status endpoint so status updates don't bump metadata.generation
      subresources:
        status: {}
      # Customize `kubectl get appdep` output columns
      additionalPrinterColumns:
        - name: Image
          type: string
          jsonPath: .spec.image
        - name: Desired
          type: integer
          jsonPath: .spec.replicas
        - name: Available
          type: integer
          jsonPath: .status.availableReplicas
        - name: Phase
          type: string
          jsonPath: .status.phase
        - name: Age
          type: date
          jsonPath: .metadata.creationTimestamp
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: ["image", "replicas"]
              properties:
                image:
                  type: string
                  minLength: 1
                replicas:
                  type: integer
                  minimum: 1
                  maximum: 50
            status:
              type: object
              properties:
                observedGeneration:
                  type: integer
                availableReplicas:
                  type: integer
                phase:
                  type: string
                conditions:
                  type: array
                  items:
                    type: object
                    required: ["type", "status", "lastTransitionTime", "reason", "message"]
                    properties:
                      type:
                        type: string
                      status:
                        type: string
                      lastTransitionTime:
                        type: string
                        format: date-time
                      reason:
                        type: string
                      message:
                        type: string


```

## Chapter 8: Step 4 — Building a Typed REST Client & Informer From Scratch

Standard `kubernetes.NewForConfig(cfg)` only knows about built-in types (`Pods`, `Deployments`). To talk to our custom `/apis/apps.acme.io/v1alpha1` endpoint using strongly typed Go structs, we build a lightweight **`rest.RESTClient`** configured with our `Scheme` and wire it into a **`cache.NewSharedIndexInformer`**.

```
// pkg/client/client.go
package client

import (
	"context"
	"time"

	"yourapp/pkg/apis/apps/v1alpha1"

	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/runtime"
	"k8s.io/apimachinery/pkg/runtime/serializer"
	"k8s.io/apimachinery/pkg/watch"
	"k8s.io/client-go/rest"
	"k8s.io/client-go/tools/cache"
)

// AppDeploymentClient provides typed CRUD operations for AppDeployment CRDs.
type AppDeploymentClient struct {
	restClient rest.Interface
	namespace  string
}

func NewAppDeploymentClient(cfg *rest.Config, namespace string) (*AppDeploymentClient, error) {
	scheme := runtime.NewScheme()
	if err := v1alpha1.AddToScheme(scheme); err != nil {
		return nil, err
	}

	// Clone config so we don't mutate caller's shared rest.Config
	crdConfig := *cfg
	crdConfig.ContentConfig.GroupVersion = &v1alpha1.SchemeGroupVersion
	crdConfig.APIPath = "/apis"
	crdConfig.NegotiatedSerializer = serializer.NewCodecFactory(scheme)
	crdConfig.UserAgent = rest.DefaultKubernetesUserAgent()

	rc, err := rest.RESTClientFor(&crdConfig)
	if err != nil {
		return nil, err
	}

	return &AppDeploymentClient{
		restClient: rc,
		namespace:  namespace,
	}, nil
}

func (c *AppDeploymentClient) Get(ctx context.Context, name string, opts metav1.GetOptions) (*v1alpha1.AppDeployment, error) {
	result := &v1alpha1.AppDeployment{}
	err := c.restClient.Get().
		Namespace(c.namespace).
		Resource("appdeployments").
		Name(name).
		VersionedParams(&opts, metav1.ParameterCodec).
		Do(ctx).
		Into(result)
	return result, err
}

func (c *AppDeploymentClient) List(ctx context.Context, opts metav1.ListOptions) (*v1alpha1.AppDeploymentList, error) {
	result := &v1alpha1.AppDeploymentList{}
	err := c.restClient.Get().
		Namespace(c.namespace).
		Resource("appdeployments").
		VersionedParams(&opts, metav1.ParameterCodec).
		Do(ctx).
		Into(result)
	return result, err
}

func (c *AppDeploymentClient) Watch(ctx context.Context, opts metav1.ListOptions) (watch.Interface, error) {
	opts.Watch = true
	return c.restClient.Get().
		Namespace(c.namespace).
		Resource("appdeployments").
		VersionedParams(&opts, metav1.ParameterCodec).
		Watch(ctx)
}

func (c *AppDeploymentClient) Update(ctx context.Context, obj *v1alpha1.AppDeployment) (*v1alpha1.AppDeployment, error) {
	result := &v1alpha1.AppDeployment{}
	err := c.restClient.Put().
		Namespace(c.namespace).
		Resource("appdeployments").
		Name(obj.Name).
		Body(obj).
		Do(ctx).
		Into(result)
	return result, err
}

// UpdateStatus hits the dedicated /status subresource endpoint!
func (c *AppDeploymentClient) UpdateStatus(ctx context.Context, obj *v1alpha1.AppDeployment) (*v1alpha1.AppDeployment, error) {
	result := &v1alpha1.AppDeployment{}
	err := c.restClient.Put().
		Namespace(c.namespace).
		Resource("appdeployments").
		Name(obj.Name).
		SubResource("status").
		Body(obj).
		Do(ctx).
		Into(result)
	return result, err
}

// NewInformer creates a SharedIndexInformer watching AppDeployments using ListWatch.
func NewInformer(c *AppDeploymentClient, resyncPeriod time.Duration) cache.SharedIndexInformer {
	lw := &cache.ListWatch{
		ListFunc: func(options metav1.ListOptions) (runtime.Object, error) {
			return c.List(context.Background(), options)
		},
		WatchFunc: func(options metav1.ListOptions) (watch.Interface, error) {
			return c.Watch(context.Background(), options)
		},
	}

	return cache.NewSharedIndexInformer(
		lw,
		&v1alpha1.AppDeployment{},
		resyncPeriod,
		cache.Indexers{cache.NamespaceIndex: cache.MetaNamespaceIndexFunc},
	)
}


```

## Chapter 9: Step 5 — Writing the Production Reconciliation Loop

Now we bring everything together into our **Controller**. Look closely at how the pieces interact:

1. **Watching Both Parent AND Child Resources:**

   * We watch `AppDeployment` (our CRD) $\rightarrow$ enqueues `"namespace/name"`.

   * We also watch built-in `Deployments` $\rightarrow$ inspects `metav1.GetControllerOf(deployment)` (its `OwnerReference`). If the Deployment is owned by an `AppDeployment`, we enqueue the **parent `AppDeployment`'s key**! That means if someone manually edits or deletes the underlying `Deployment`, our Operator immediately heals it!

2. **Finalizer Lifecycle:**

   * If `DeletionTimestamp.IsZero()` and our finalizer isn't attached yet, add it and return (the update event will re-trigger `reconcile`).

   * If `!DeletionTimestamp.IsZero()`, run external cleanup logic, remove the finalizer, and update.

3. **Desired vs. Actual Convergence:**

   * Fetch the child `Deployment` from the local `DeploymentLister` cache.

   * If `NotFound`, create it with `metav1.NewControllerRef(...)` set to the `AppDeployment`.

   * If it exists, check if `Image` or `Replicas` drifted from `AppDeployment.Spec`. If drifted, `DeepCopy()` the `Deployment` and `Update()` it.

   * Finally, sync `AppDeployment.Status` via `UpdateStatus()` only if status fields actually changed (preventing unnecessary API writes).

```
// pkg/controller/operator.go
package controller

import (
	"context"
	"errors"
	"fmt"
	"log/slog"
	"slices"
	"sync"
	"time"

	"yourapp/pkg/apis/apps/v1alpha1"
	crdclient "yourapp/pkg/client"

	appsv1 "k8s.io/api/apps/v1"
	corev1 "k8s.io/api/core/v1"
	apierrors "k8s.io/apimachinery/pkg/api/errors"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/client-go/informers"
	"k8s.io/client-go/kubernetes"
	appslisters "k8s.io/client-go/listers/apps/v1"
	"k8s.io/client-go/tools/cache"
	"k8s.io/client-go/util/workqueue"
)

const (
	finalizerName = "apps.acme.io/finalizer"
	maxRetries    = 10
)

type AppDeploymentOperator struct {
	kubeClient       kubernetes.Interface
	customClient     *crdclient.AppDeploymentClient
	crdInformer      cache.SharedIndexInformer
	deploymentLister appslisters.DeploymentLister
	deploymentSynced cache.InformerSynced
	queue            workqueue.TypedRateLimitingInterface[string]
	logger           *slog.Logger
}

func NewAppDeploymentOperator(
	kubeClient kubernetes.Interface,
	customClient *crdclient.AppDeploymentClient,
	kubeInformerFactory informers.SharedInformerFactory,
	crdInformer cache.SharedIndexInformer,
	logger *slog.Logger,
) (*AppDeploymentOperator, error) {
	deployInformer := kubeInformerFactory.Apps().V1().Deployments()

	queue := workqueue.NewTypedRateLimitingQueueWithConfig(
		workqueue.DefaultTypedControllerRateLimiter[string](),
		workqueue.TypedRateLimitingQueueConfig[string]{Name: "appdeployment-operator"},
	)

	op := &AppDeploymentOperator{
		kubeClient:       kubeClient,
		customClient:     customClient,
		crdInformer:      crdInformer,
		deploymentLister: deployInformer.Lister(),
		deploymentSynced: deployInformer.Informer().HasSynced,
		queue:            queue,
		logger:           logger,
	}

	// 1. Watch primary Custom Resource: AppDeployment
	_, err := crdInformer.AddEventHandler(cache.ResourceEventHandlerFuncs{
		AddFunc:    op.enqueueCRD,
		UpdateFunc: func(_, newObj any) { op.enqueueCRD(newObj) },
		DeleteFunc: op.enqueueCRD,
	})
	if err != nil {
		return nil, err
	}

	// 2. Watch owned child resource: Deployment
	// If someone modifies or deletes our managed Deployment, wake up the parent AppDeployment!
	_, err = deployInformer.Informer().AddEventHandler(cache.ResourceEventHandlerFuncs{
		AddFunc:    op.enqueueOwnerFromChild,
		UpdateFunc: func(_, newObj any) { op.enqueueOwnerFromChild(newObj) },
		DeleteFunc: op.enqueueOwnerFromChild,
	})
	if err != nil {
		return nil, err
	}

	return op, nil
}

func (op *AppDeploymentOperator) enqueueCRD(obj any) {
	key, err := cache.DeletionHandlingMetaNamespaceKeyFunc(obj)
	if err == nil {
		op.queue.Add(key)
	}
}

func (op *AppDeploymentOperator) enqueueOwnerFromChild(obj any) {
	var metaObj metav1.Object
	switch t := obj.(type) {
	case metav1.Object:
		metaObj = t
	case cache.DeletedFinalStateUnknown:
		if m, ok := t.Obj.(metav1.Object); ok {
			metaObj = m
		}
	}
	if metaObj == nil {
		return
	}

	// Check if this Deployment is owned by an AppDeployment
	ownerRef := metav1.GetControllerOf(metaObj)
	if ownerRef == nil ||
		ownerRef.APIVersion != v1alpha1.SchemeGroupVersion.String() ||
		ownerRef.Kind != "AppDeployment" {
		return
	}

	// Enqueue the parent AppDeployment's key ("namespace/ownerName")
	op.queue.Add(metaObj.GetNamespace() + "/" + ownerRef.Name)
}

func (op *AppDeploymentOperator) Run(ctx context.Context, workers int) error {
	defer op.queue.ShutDown()

	op.logger.Info("waiting for informer caches to sync")
	if !cache.WaitForCacheSync(ctx.Done(), op.crdInformer.HasSynced, op.deploymentSynced) {
		return errors.New("timed out waiting for caches to sync")
	}

	op.logger.Info("caches synced, starting operator workers", slog.Int("workers", workers))
	var wg sync.WaitGroup
	for i := 0; i < workers; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for op.processNextItem(ctx) {
			}
		}()
	}

	<-ctx.Done()
	op.logger.Info("shutting down operator gracefully")
	op.queue.ShutDownWithDrain()
	wg.Wait()
	return nil
}

func (op *AppDeploymentOperator) processNextItem(ctx context.Context) bool {
	key, shutdown := op.queue.Get()
	if shutdown {
		return false
	}
	defer op.queue.Done(key)

	reconcileCtx, cancel := context.WithTimeout(ctx, 20*time.Second)
	defer cancel()

	if err := op.reconcile(reconcileCtx, key); err != nil {
		if op.queue.NumRequeues(key) < maxRetries {
			op.logger.Warn("reconciliation failed, scheduling retry",
				slog.String("key", key),
				slog.Int("attempt", op.queue.NumRequeues(key)+1),
				slog.Any("err", err),
			)
			op.queue.AddRateLimited(key)
			return true
		}
		op.logger.Error("dropping resource after max retries", slog.String("key", key), slog.Any("err", err))
	}

	op.queue.Forget(key)
	return true
}

func (op *AppDeploymentOperator) reconcile(ctx context.Context, key string) error {
	namespace, name, err := cache.SplitMetaNamespaceKey(key)
	if err != nil {
		return nil
	}

	// 1. Fetch latest AppDeployment from local Indexer cache
	rawObj, exists, err := op.crdInformer.GetIndexer().GetByKey(key)
	if err != nil {
		return err
	}
	if !exists {
		// Resource already deleted from etcd
		return nil
	}
	appDep := rawObj.(*v1alpha1.AppDeployment).DeepCopy()

	// 2. Handle Deletion & Finalizer Cleanup
	if !appDep.DeletionTimestamp.IsZero() {
		if slices.Contains(appDep.Finalizers, finalizerName) {
			op.logger.Info("running finalizer cleanup before deletion", slog.String("key", key))
			// Example: clean up external DNS, cloud load balancers, or S3 buckets here

			// Remove finalizer so Kubernetes can delete the CR from etcd
			appDep.Finalizers = slices.DeleteFunc(appDep.Finalizers, func(f string) bool {
				return f == finalizerName
			})
			if _, err := op.customClient.Update(ctx, appDep); err != nil {
				return fmt.Errorf("remove finalizer: %w", err)
			}
		}
		return nil
	}

	// 3. Ensure Finalizer is registered on active resources
	if !slices.Contains(appDep.Finalizers, finalizerName) {
		appDep.Finalizers = append(appDep.Finalizers, finalizerName)
		if _, err := op.customClient.Update(ctx, appDep); err != nil {
			return fmt.Errorf("add finalizer: %w", err)
		}
		// Updating metadata triggers a watch event; exit cleanly and reconcile on the next pass
		return nil
	}

	// 4. Reconcile Desired Child Deployment
	deploy, err := op.deploymentLister.Deployments(namespace).Get(name)
	if apierrors.IsNotFound(err) {
		desiredDeploy := buildDeploymentForApp(appDep)
		deploy, err = op.kubeClient.AppsV1().Deployments(namespace).Create(ctx, desiredDeploy, metav1.CreateOptions{})
		if err != nil {
			return fmt.Errorf("create child deployment: %w", err)
		}
		op.logger.Info("created child deployment", slog.String("key", key))
	} else if err != nil {
		return err
	} else {
		// Check for configuration drift between AppDeployment.Spec and existing Deployment
		currentImage := deploy.Spec.Template.Spec.Containers[0].Image
		currentReplicas := int32(1)
		if deploy.Spec.Replicas != nil {
			currentReplicas = *deploy.Spec.Replicas
		}

		if currentImage != appDep.Spec.Image || currentReplicas != appDep.Spec.Replicas {
			updatedDeploy := deploy.DeepCopy()
			updatedDeploy.Spec.Replicas = &appDep.Spec.Replicas
			updatedDeploy.Spec.Template.Spec.Containers[0].Image = appDep.Spec.Image

			deploy, err = op.kubeClient.AppsV1().Deployments(namespace).Update(ctx, updatedDeploy, metav1.UpdateOptions{})
			if err != nil {
				return fmt.Errorf("update child deployment: %w", err)
			}
			op.logger.Info("updated drifted child deployment", slog.String("key", key))
		}
	}

	// 5. Update AppDeployment /status Subresource (only if status changed)
	phase := "Progressing"
	if deploy.Status.AvailableReplicas == appDep.Spec.Replicas && deploy.Status.ObservedGeneration >= deploy.Generation {
		phase = "Ready"
	}

	if appDep.Status.ObservedGeneration != appDep.Generation ||
		appDep.Status.AvailableReplicas != deploy.Status.AvailableReplicas ||
		appDep.Status.Phase != phase {

		appDep.Status.ObservedGeneration = appDep.Generation
		appDep.Status.AvailableReplicas = deploy.Status.AvailableReplicas
		appDep.Status.Phase = phase

		if _, err := op.customClient.UpdateStatus(ctx, appDep); err != nil {
			return fmt.Errorf("update appdeployment status: %w", err)
		}
	}

	return nil
}

// buildDeploymentForApp constructs a Kubernetes Deployment owned by the parent AppDeployment.
func buildDeploymentForApp(appDep *v1alpha1.AppDeployment) *appsv1.Deployment {
	labels := map[string]string{
		"app.kubernetes.io/name":       appDep.Name,
		"app.kubernetes.io/managed-by": "appdeployment-operator",
	}

	return &appsv1.Deployment{
		ObjectMeta: metav1.ObjectMeta{
			Name:      appDep.Name,
			Namespace: appDep.Namespace,
			Labels:    labels,
			// OwnerReference enables automatic Kubernetes Garbage Collection
			// and lets our Deployment informer map events back to AppDeployment!
			OwnerReferences: []metav1.OwnerReference{
				*metav1.NewControllerRef(appDep, v1alpha1.SchemeGroupVersion.WithKind("AppDeployment")),
			},
		},
		Spec: appsv1.DeploymentSpec{
			Replicas: &appDep.Spec.Replicas,
			Selector: &metav1.LabelSelector{
				MatchLabels: labels,
			},
			Template: corev1.PodTemplateSpec{
				ObjectMeta: metav1.ObjectMeta{Labels: labels},
				Spec: corev1.PodSpec{
					Containers: []corev1.Container{
						{
							Name:  "app",
							Image: appDep.Spec.Image,
						},
					},
				},
			},
		},
	}
}


```

# Part III: Production Hardening & Modern Frameworks

## Chapter 10: Handling Production Edge Cases

### 10.1 Optimistic Concurrency (`409 Conflict: the object has been modified`)

Every Kubernetes object carries a `metadata.resourceVersion`. When you read an object from your Informer cache and call `Update()` or `UpdateStatus()`, `kube-apiserver` checks whether `resourceVersion` still matches what is currently in `etcd`.

* If another controller or user modified that object a millisecond earlier, `kube-apiserver` rejects your write with **`409 Conflict`**.

* **Why this is actually good:** It prevents your controller from silently overwriting someone else's changes! Because our `processNextItem` loop returns the `409 Conflict` error, `queue.AddRateLimited(key)` immediately re-queues the key, reads the newer cached version on the next pass, and retries cleanly.

### 10.2 `Generation` vs. `ObservedGeneration`

Users and CI/CD pipelines (`kubectl rollout status` or ArgoCD) need a reliable way to know whether your Operator has finished applying the latest `spec` change:

* Whenever `spec` is modified, Kubernetes automatically increments `metadata.generation` (e.g., from `3` to `4`).

* Your Operator copies `appDep.Generation` into `appDep.Status.ObservedGeneration` **only after** it has reconciled the child resources for generation `4`.

* If `status.observedGeneration < metadata.generation`, external tools know immediately that your Operator is still working on the latest update.

### 10.3 High Availability with Leader Election (`resourcelock`)

In production, you deploy **2 or 3 replicas** of your Operator Pod so a node failure doesn't stall cluster reconciliation. To prevent all 3 replicas from reconciling the same resources simultaneously, wrap your startup inside `k8s.io/client-go/tools/leaderelection`:

```
// cmd/operator/main.go
package main

import (
	"context"
	"log/slog"
	"os"
	"os/signal"
	"syscall"
	"time"

	crdclient "yourapp/pkg/client"
	"yourapp/pkg/controller"

	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/client-go/informers"
	"k8s.io/client-go/kubernetes"
	"k8s.io/client-go/rest"
	"k8s.io/client-go/tools/leaderelection"
	"k8s.io/client-go/tools/leaderelection/resourcelock"
)

func main() {
	logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
	ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer stop()

	cfg, err := rest.InClusterConfig()
	if err != nil {
		logger.Error("failed to load in-cluster config", slog.Any("err", err))
		os.Exit(1)
	}

	kubeClient, err := kubernetes.NewForConfig(cfg)
	if err != nil {
		logger.Error("failed to init kube client", slog.Any("err", err))
		os.Exit(1)
	}

	targetNS := "default"
	customClient, err := crdclient.NewAppDeploymentClient(cfg, targetNS)
	if err != nil {
		logger.Error("failed to init custom CRD client", slog.Any("err", err))
		os.Exit(1)
	}

	// Unique identity for this pod replica (e.g., POD_NAME downward API env var)
	podID, _ := os.Hostname()

	lock := &resourcelock.LeaseLock{
		LeaseMeta: metav1.ObjectMeta{
			Name:      "appdeployment-operator-lock",
			Namespace: "kube-system",
		},
		Client: kubeClient.CoordinationV1(),
		LockConfig: resourcelock.ResourceLockConfig{
			Identity: podID,
		},
	}

	leaderelection.RunOrDie(ctx, leaderelection.LeaderElectionConfig{
		Lock:            lock,
		ReleaseOnCancel: true,
		LeaseDuration:   15 * time.Second,
		RenewDeadline:   10 * time.Second,
		RetryPeriod:     2 * time.Second,
		Callbacks: leaderelection.LeaderCallbacks{
			OnStartedLeading: func(leaderCtx context.Context) {
				logger.Info("acquired leadership, starting informers and operator", slog.String("id", podID))

				kubeFactory := informers.NewSharedInformerFactoryWithOptions(
					kubeClient, 0, informers.WithNamespace(targetNS),
				)
				crdInformer := crdclient.NewInformer(customClient, 0)

				op, err := controller.NewAppDeploymentOperator(
					kubeClient, customClient, kubeFactory, crdInformer, logger,
				)
				if err != nil {
					logger.Error("failed to build operator", slog.Any("err", err))
					os.Exit(1)
				}

				// Start both built-in Deployment informer and custom CRD informer
				kubeFactory.Start(leaderCtx.Done())
				go crdInformer.Run(leaderCtx.Done())

				if err := op.Run(leaderCtx, 4); err != nil {
					logger.Error("operator exited with error", slog.Any("err", err))
				}
			},
			OnStoppedLeading: func() {
				logger.Warn("lost leadership, exiting process cleanly")
				os.Exit(0)
			},
		},
	})
}


```

## Chapter 11: From Scratch (`client-go`) vs. `controller-runtime` (Kubebuilder)

Now that you understand every internal mechanism from scratch, you will immediately recognize how popular frameworks like **Kubebuilder** and **Operator SDK** (`sigs.k8s.io/controller-runtime`) automate these exact steps:

| Concept You Built From Scratch | How `controller-runtime` / Kubebuilder Abstracts It | 
| ----- | ----- | 
| `types.go` + manual `DeepCopyObject()` | `controller-gen object` generates `zz_generated.deepcopy.go` from `+kubebuilder:object:root=true` markers | 
| Hand-written `crd.yaml` OpenAPI schema | `controller-gen crd` generates `crd.yaml` directly from Go struct tags (`+kubebuilder:validation:Minimum=1`) | 
| `runtime.Scheme` + `AddToScheme` | `mgr.GetScheme()` initialized via `utilruntime.Must(appsv1alpha1.AddToScheme(scheme))` | 
| Manual `SharedIndexInformer` + `ListWatch` | `mgr.GetCache()` lazily creates Informers on first `r.Get()` or `r.List()` call | 
| `workqueue` + `OwnerReference` event handlers | `ctrl.NewControllerManagedBy(mgr).For(&AppDeployment{}).Owns(&appsv1.Deployment{}).Complete(r)` | 
| `LeaseLock` leader election setup | `LeaderElection: true, LeaderElectionID: "..."` inside `ctrl.Options` | 

Understanding the underlying `client-go` plumbing (`Scheme`, `ListWatch`, `DeltaFIFO`, `Indexer`, `OwnerReferences`, `Finalizers`, and `/status` subresources) makes debugging production operators effortless—whether you write them with pure `client-go` or Kubebuilder!
