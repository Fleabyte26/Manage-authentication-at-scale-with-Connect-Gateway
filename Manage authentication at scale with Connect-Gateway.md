# Manage authentication at scale with Connect Gateway

One checkpoint: Task 2. Tasks 1, 3 and 4 are not scored but Task 2 needs Task 1.

## Known lab traps/bugs (read first)

1. Lab text is wrong about Task 3: it says activating the service account only affects the new tab. It does not. `gcloud auth activate-service-account` switches the account for the whole Cloud Shell, every tab. If you forget to switch back, Task 4 and anything else runs as the restricted service account and fails with permission errors. The Task 3 block here saves your student account first and switches back at the end, so no second tab is needed.
2. The context names contain your project ID and the fleet location, which differ in every lab instance. Here they are read from kubectl and saved to files, nothing is typed by hand.
3. In Task 3 the last `kubectl get nodes` is supposed to fail (Forbidden). That failure is the point of the task: the service account may see gke-cluster-2 but not gke-cluster-1.
4. The lab says "three pods" where it means three nodes.
5. "already exists" from a rename in Task 4 only means you pasted the block twice. Harmless.
6. The checker lags. If a check fails, wait 30-60 seconds and click again.
7. Trust the countdown on your lab page, not the advertised duration.

## Task 1. Fleet check and Connect Gateway credentials

```bash
gcloud config get-value project > ~/project
gcloud config get-value account > ~/student
gcloud container fleet memberships list
gcloud container fleet memberships get-credentials gke-cluster-1
kubectl get nodes
gcloud container fleet memberships get-credentials gke-cluster-2
kubectl get nodes
kubectl config get-contexts -o name | grep gke-cluster-1 > ~/ctx1
kubectl config get-contexts -o name | grep gke-cluster-2 > ~/ctx2
cat ~/ctx2 | cut -d_ -f3 > ~/location
printf 'cluster2-viewer-sa@%s.iam.gserviceaccount.com\n' `cat ~/project` > ~/sa
head ~/project ~/student ~/ctx1 ~/ctx2 ~/location ~/sa
```

You should see both clusters in the fleet, three nodes listed twice (once per cluster), and then six saved values: project, your student account, two context names starting with connectgateway_, the location, and the service account email. None may be empty.

## Task 2. Restricted access with RBAC

Block 1 - check the service account, give it the two fleet roles, create the ClusterRole on gke-cluster-2:

```bash
gcloud iam service-accounts describe `cat ~/sa` --project=`cat ~/project`
gcloud projects add-iam-policy-binding `cat ~/project` --member="serviceAccount:`cat ~/sa`" --role="roles/gkehub.gatewayAdmin" --condition=None > /dev/null
gcloud projects add-iam-policy-binding `cat ~/project` --member="serviceAccount:`cat ~/sa`" --role="roles/gkehub.viewer" --condition=None > /dev/null
cat <<'EOF' > ~/cloud-console-reader.yaml
kind: ClusterRole
apiVersion: rbac.authorization.k8s.io/v1
metadata:
  name: cloud-console-reader
rules:
- apiGroups: [""]
  resources: ["nodes", "persistentvolumes", "pods"]
  verbs: ["get", "list", "watch"]
- apiGroups: ["storage.k8s.io"]
  resources: ["storageclasses"]
  verbs: ["get", "list", "watch"]
EOF
kubectl --context=`cat ~/ctx2` apply -f ~/cloud-console-reader.yaml
gcloud projects get-iam-policy `cat ~/project` --flatten="bindings[].members" --filter="bindings.members:cluster2-viewer-sa" --format="value(bindings.role)"
```

You should see the service account details, "clusterrole.rbac.authorization.k8s.io/cloud-console-reader created", and the two roles roles/gkehub.gatewayAdmin and roles/gkehub.viewer.

Block 2 - bind the role to the service account on gke-cluster-2 only, and create its key:

```bash
gcloud container fleet memberships generate-gateway-rbac --membership=gke-cluster-2 --role=clusterrole/cloud-console-reader --users=`cat ~/sa` --project=`cat ~/project` --kubeconfig ~/.kube/config --context=`cat ~/ctx2` --apply --quiet
gcloud iam service-accounts keys create ~/cluster2-viewer-sa-key.json --iam-account=`cat ~/sa` --project=`cat ~/project`
ls -l ~/cluster2-viewer-sa-key.json
```

You should see the RBAC policy applied to the cluster and the key file listed.

Check my progress: Configure restricted cluster access using RBAC.

## Task 3. Test the restriction

One block, same tab. It acts as the service account, tests both clusters, and switches back to your student account:

```bash
gcloud auth activate-service-account `cat ~/sa` --key-file ~/cluster2-viewer-sa-key.json
gcloud container fleet memberships get-credentials gke-cluster-2 --project=`cat ~/project` --location=`cat ~/location`
kubectl get nodes
gcloud container fleet memberships get-credentials gke-cluster-1 --project=`cat ~/project` --location=`cat ~/location`
kubectl get nodes
gcloud config set account `cat ~/student`
gcloud auth list
```

You should see three nodes for gke-cluster-2, then an error (Forbidden or permission denied) for gke-cluster-1, and finally your student account marked with the star as ACTIVE. If the star is on cluster2-viewer-sa, run `gcloud config set account` with the value from `cat ~/student` again before going on.

## Task 4. Switch and rename contexts

```bash
kubectl config get-contexts
kubectl config use-context `cat ~/ctx1`
kubectl config rename-context `cat ~/ctx1` testing-cluster
kubectl config rename-context `cat ~/ctx2` production-cluster
kubectl config use-context testing-cluster
kubectl get nodes
kubectl config use-context production-cluster
kubectl get nodes
kubectl config get-contexts
```

You should see three nodes for each cluster, and a final list with testing-cluster and production-cluster, the star on production-cluster.
