# Elasticsearch on Kubernetes with ECK — resilience lab

Personal lab: Elasticsearch and Kibana running on a local Kubernetes cluster (kind), managed by the
Elastic Cloud on Kubernetes (ECK) operator. I deployed it, then broke it on purpose to see how the
operator and Elasticsearch react.

**Stack:** kind (Kubernetes v1.37) · Helm 4 · ECK operator 3.6.0 · Elasticsearch and Kibana 9.4.3 → 9.4.4

## What I tested

| Scenario | What happened | Why |
|---|---|---|
| Delete the Elasticsearch pod with data in it | The pod came back and the document was still there | The StatefulSet gives each pod a stable identity and its own PVC (`elasticsearch-data-quickstart-es-default-0`), which survives the pod |
| Single-node cluster stuck in **yellow** | One replica shard unassigned | `allocation/explain` showed two deciders saying NO: `same_shard` (a replica never goes on its primary's node) and `disk_threshold` (host disk at 86%, above the 85% low watermark) |
| Scale from 1 to 3 nodes | Yellow → green in about 5 seconds | Replicas could be placed on other nodes. Unassigned shards briefly jumped from 2 to 24, because system indices with `auto_expand_replicas: 0-1` gained a replica as soon as nodes joined |
| Rolling upgrade 9.4.3 → 9.4.4 | No downtime; the elected master moved from `-0` to `-2` | ECK sets the StatefulSet to `OnDelete` and restarts one node at a time, after checking that it is safe |
| Upgrade Kibana | Brief Kibana outage | Kibana cannot run two versions side by side, and must never be newer than Elasticsearch, so ECK upgrades it last |

## Findings worth knowing

**The operator's safety checks.** During the upgrade, the operator logs showed the predicates that blocked
a restart until it was safe:

```
"failed_predicates":{"do_not_restart_healthy_node_if_MaxUnavailable_reached":["quickstart-es-default-0"]}
"failed_predicates":{"if_yellow_only_restart_upgrading_nodes_with_unassigned_replicas":["quickstart-es-default-0"]}
"message":"Deleting pod for rolling upgrade", "pod_name":"quickstart-es-default-0"
```

That is the difference between an operator and a plain rollout: it knows how the application works.

**Disk watermarks on kind.** The `local-path` StorageClass stores volumes on the host disk, so Elasticsearch
sees the host's disk usage. With the host above 85%, replicas would not be allocated even with 3 nodes.
For the lab only, I raised the watermarks (90/93/95%). In production the fix is more disk, ILM or more
nodes, not higher thresholds.

**Why 3 master-eligible nodes.** Master election needs a majority. With 3 nodes the cluster survives losing
one; with 2 it survives none, since 1 of 2 is not a majority.

**What ECK created from about 20 lines of YAML.** A StatefulSet and PVC, 5 Services (client HTTP, internal
HTTP for the operator, transport, headless, Kibana), two separate PKIs (HTTP and node-to-node transport),
users with random passwords, and the Kibana ↔ Elasticsearch connection.

**The first failure was not Kubernetes.** `kind create cluster` failed with
`failed to add the host <=> sandbox pair interfaces: operation not supported`. The kernel had been updated
without a reboot, so the running kernel's `veth` module was no longer on disk
(`uname -r` did not match `/usr/lib/modules`). A reboot fixed it.

## How to reproduce

```bash
# Cluster
kind create cluster --name eck-lab

# Operator
helm repo add elastic https://helm.elastic.co
helm repo update
helm install elastic-operator elastic/eck-operator -n elastic-system --create-namespace

# Elasticsearch + Kibana
kubectl create namespace elastic
kubectl config set-context --current --namespace=elastic
kubectl apply -f quickstart.yaml
kubectl get elasticsearch,kibana

# Access
PASS=$(kubectl get secret quickstart-es-elastic-user -o go-template='{{.data.elastic | base64decode}}')
kubectl port-forward service/quickstart-es-http 9200 &
curl -sk -u "elastic:$PASS" "https://localhost:9200/_cluster/health?pretty"
```

Useful commands while breaking it:

```bash
# Why is a shard unassigned?
curl -sk -u "elastic:$PASS" "https://localhost:9200/_cluster/allocation/explain?pretty"

# Watch health from inside the cluster (a port-forward dies when its pod restarts)
kubectl run watcher --image=curlimages/curl --restart=Never --env="PASS=$PASS" --command -- \
  sh -c 'while true; do curl -sk -u "elastic:$PASS" "https://quickstart-es-http:9200/_cat/health?h=timestamp,status,node.total,init,unassign"; sleep 3; done'
kubectl logs -f watcher

# Operator decisions during an upgrade
kubectl logs -n elastic-system sts/elastic-operator -f
```

`node.store.allow_mmap: false` in `quickstart.yaml` avoids raising `vm.max_map_count` on the host. In
production you would set that sysctl on the nodes instead.

## Clean up

```bash
kind delete cluster --name eck-lab
```
