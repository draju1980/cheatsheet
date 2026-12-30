# Set up Argo CD

[Back to Kubernetes](README.md)

Daily use, applications and access rules: [argocd.md](argocd.md).

## 1. Install

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server --timeout=300s
kubectl -n argocd get pods
```

- **`--server-side` is needed now.** Older guides do not have it. Then you get `applicationsets.argoproj.io is invalid: metadata.annotations: Too long`.
- Give a version, such as `v3.6.7`. The branch `stable` in the address changes without telling you.
- For production take `manifests/ha/install.yaml`. It needs three nodes.
- Another namespace than `argocd`? Change it in the `ClusterRoleBinding` objects too.

The command line tool: `brew install argocd`, or for Linux:

```bash
V=v3.6.7
curl -fsSLO "https://github.com/argoproj/argo-cd/releases/download/$V/argocd-linux-amd64"
curl -fsSL "https://github.com/argoproj/argo-cd/releases/download/$V/cli_checksums.txt" | grep 'argocd-linux-amd64$' | sha256sum -c -
sudo install -m 755 argocd-linux-amd64 /usr/local/bin/argocd
argocd version --client
```

## 2. Reach it

**From your machine only.** Good for the setup and for small teams:

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open `https://localhost:8080`. The certificate is self-signed, so the browser warns you.

**With a load balancer:**

```bash
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'
kubectl -n argocd get svc argocd-server -w              # wait for EXTERNAL-IP
```

**This puts Argo CD on the internet**, with a self-signed certificate and an `admin` account. It is a door to all your clusters. Before you do it, change the password (step 4), and limit who may connect:

```bash
kubectl patch svc argocd-server -n argocd \
  -p '{"spec": {"type": "LoadBalancer", "loadBalancerSourceRanges": ["203.0.113.0/24"]}}'
```

Better: an internal load balancer, or an Ingress with a real certificate and single sign-on. Back to private: the same command with `"type": "ClusterIP"`.

**With an Ingress** that does TLS itself, Argo CD must speak plain HTTP inside. Otherwise you get endless redirects:

```bash
kubectl -n argocd patch configmap argocd-cmd-params-cm --type merge -p '{"data": {"server.insecure": "true"}}'
kubectl -n argocd rollout restart deploy/argocd-server
```

## 3. First password

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
argocd admin initial-password -n argocd                 # the same, shorter
```

## 4. Log in

```bash
argocd login localhost:8080 --username admin --insecure       # with port-forward. Asks for the password
argocd login ARGOCD_IP --username admin --insecure            # load balancer with the self-signed certificate
argocd login argocd.example.com --sso                         # real certificate and single sign-on
```

```text
'admin:login' logged in successfully
Context 'ARGOCD_IP' updated
```

- Do not write `--password` in the command. It stays in the shell history, and others see it in `ps`.
- `--insecure` does not check the certificate. Fine for `localhost`. Over the internet, somebody in between could read your password. So get a real certificate soon.
- Errors about gRPC behind an Ingress or a proxy: add `--grpc-web`.

**Change the password at once, and delete the first one:**

```bash
argocd account update-password
kubectl -n argocd delete secret argocd-initial-admin-secret
```

| Command | Use |
|---|---|
| `argocd context` | Servers that you know. `argocd context NAME` changes |
| `argocd account get-user-info` | Who am I? |
| `argocd logout NAME` | Log out |
| `argocd login --core` | Without the server, only with your `kubectl` rights. Set the namespace first: `kubectl config set-context --current --namespace=argocd` |

## 5. Add a Git repository

Make a **deploy key** for this one repository, with read rights only. Do not use your own SSH key:

```bash
ssh-keygen -t ed25519 -N '' -C argocd-config -f ./argocd-config
gh repo deploy-key add ./argocd-config.pub --repo ACME/gitops-config --title argocd      # read only by default
argocd repo add git@github.com:ACME/gitops-config.git --ssh-private-key-path ./argocd-config
argocd repo list                                                                         # STATUS: Successful
rm ./argocd-config
```

| Case | Command |
|---|---|
| Public | `argocd repo add https://github.com/ACME/gitops-config.git` |
| Many repositories of one organization | A GitHub App: `argocd repocreds add https://github.com/ACME --github-app-id ID --github-app-installation-id ID --github-app-private-key-path key.pem` |
| Helm charts | `argocd repo add https://charts.example.com --type helm --name example` |
| Helm charts in a registry | `argocd repo add registry.example.com/charts --type helm --name charts --enable-oci` |

| Error | Fix |
|---|---|
| `ssh: handshake failed: knownhosts: key is unknown` | Own Git server. Look at its key, then `ssh-keyscan git.example.com \| argocd cert add-ssh --batch` |
| `Repository not found`, `authentication required` | Deploy key is missing, or on another repository |
| `x509: certificate signed by unknown authority` | `argocd cert add-tls git.example.com --from ca.pem` |

## 6. Add a cluster

The cluster where Argo CD runs is already there, as `in-cluster`. You need this only for **other** clusters:

```bash
kubectl config get-contexts -o name
argocd cluster add CONTEXT_NAME --name prod-eu
```

```text
WARNING: This will create a service account `argocd-manager` on the cluster referenced by context
`CONTEXT_NAME` with full cluster level privileges. Do you want to continue [y/N]? y
INFO[0007] ServiceAccount "argocd-manager" created in namespace "kube-system"
INFO[0007] ClusterRole "argocd-manager-role" created
INFO[0008] ClusterRoleBinding "argocd-manager-role-binding" created
INFO[0008] Created bearer token secret for ServiceAccount "argocd-manager"
Cluster 'https://CLUSTER_ID.k8s.example.com' added
```

**Take the warning seriously.** Argo CD gets a token that **never expires**, with full rights on that cluster. Who breaks into Argo CD, has all clusters.

| Safer | How |
|---|---|
| Only certain namespaces | `argocd cluster add CONTEXT --namespace shop --namespace pay`. Then it cannot make cluster-wide objects |
| No token at all, in the cloud | Workload identity: `--aws-role-arn` with `--aws-cluster-name` on EKS |
| Production and test apart | One Argo CD for each |
| Another token | Make a new one, then delete the secret in `kube-system`, and add the cluster again with `--upsert` |

## 7. Look at the clusters

```bash
argocd cluster list
```

```text
SERVER                                NAME        VERSION  STATUS   MESSAGE                                                  PROJECT
https://CLUSTER_ID.k8s.example.com    prod-eu              Unknown  Cluster has no applications and is not being monitored.
https://kubernetes.default.svc        in-cluster           Unknown  Cluster has no applications and is not being monitored.
```

**`Unknown` is normal here.** It becomes `Successful` as soon as the first application uses the cluster.

| Command | Use |
|---|---|
| `argocd cluster get NAME` | Details |
| `argocd cluster rm NAME` | Remove from Argo CD. The service account in the other cluster stays, so delete it there too |

## 8. First application

```bash
argocd app create guestbook --repo https://github.com/argoproj/argocd-example-apps.git --path guestbook \
  --dest-server https://kubernetes.default.svc --dest-namespace guestbook --sync-option CreateNamespace=true
argocd app diff guestbook
argocd app sync guestbook
argocd app wait guestbook --health --timeout 300
argocd app delete guestbook                              # deletes what it runs too
```

For real use, write [Applications](argocd.md#application) as files in Git.

## The same as files

Repositories and clusters are only Secrets with a label. So you can keep the setup in Git, encrypted with [SOPS or External Secrets](../devsecops/sops.md):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: repo-gitops-config
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: repository
stringData:
  type: git
  url: git@github.com:ACME/gitops-config.git
  sshPrivateKey: |
    -----BEGIN OPENSSH PRIVATE KEY-----
    ENCRYPT_THIS
    -----END OPENSSH PRIVATE KEY-----
---
apiVersion: v1
kind: Secret
metadata:
  name: cluster-prod-eu
  namespace: argocd
  labels:
    argocd.argoproj.io/secret-type: cluster
    env: prod
stringData:
  name: prod-eu
  server: https://CLUSTER_ID.k8s.example.com
  config: |
    {"bearerToken": "TOKEN", "tlsClientConfig": {"caData": "BASE64_CA"}}
```

An ApplicationSet can choose clusters by such labels, for example `env: prod`.

## After the setup

- [ ] First password changed, secret deleted
- [ ] Single sign-on works, then `admin.enabled: "false"` in `argocd-cm`
- [ ] `policy.default` is empty or `role:readonly`: [access rules](argocd.md#security)
- [ ] A project for each team. Nobody uses `default`
- [ ] Not open to the internet, real certificate
- [ ] Webhook from Git, so that it does not wait some minutes
- [ ] Backup: `argocd admin export -n argocd > argocd-backup.yaml`. **It holds secrets.** Encrypt it
- [ ] Argo CD manages its own installation from Git

## Upgrade

1. Read the upgrade notes for each minor version between yours and the new one.
2. Backup, as above.
3. The install command again with the new version. `--force-conflicts` takes back fields that you changed by hand, so keep your changes in Kustomize.
4. `argocd version`, `argocd app list`

## Remove it

**Destructive.** An Application with a finalizer deletes everything it runs. To keep the apps, first remove the finalizers:

```bash
kubectl -n argocd get applications -o name | xargs -r -I{} kubectl -n argocd patch {} --type merge -p '{"metadata": {"finalizers": null}}'
kubectl delete -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/install.yaml
```
