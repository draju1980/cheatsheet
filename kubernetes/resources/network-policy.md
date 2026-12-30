# NetworkPolicy

[Back to Kubernetes resources](README.md)

A firewall for pods, by label. Short name: `netpol`.

## How it works

- Without a policy, every pod reaches every pod.
- As soon as a policy selects a pod, everything it does not allow is blocked, for that direction.
- Policies only allow. They add up.
- **The CNI must support them.** Calico and Cilium do. Flannel alone ignores them without a word.

The basic set (deny all, DNS, app to database) is in [networking/kubernetes.md](../../networking/kubernetes.md#network-policies).

## From the gateway, and from monitoring

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: web-ingress
spec:
  podSelector:
    matchLabels: {app: web}
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: {kubernetes.io/metadata.name: gateway}
      ports:
        - {protocol: TCP, port: 8080}
    - from:
        - namespaceSelector:
            matchLabels: {kubernetes.io/metadata.name: monitoring}
          podSelector:
            matchLabels: {app.kubernetes.io/name: prometheus}
      ports:
        - {protocol: TCP, port: 9090}
```

`namespaceSelector` and `podSelector` in **one** list item mean "and". As two items with a dash each, they mean "or", which opens far more. This is the most common mistake.

## To the internet, but not to the cloud metadata

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: egress-https
spec:
  podSelector:
    matchLabels: {needs-internet: "true"}
  policyTypes: [Egress]
  egress:
    - to:
        - ipBlock:
            cidr: 0.0.0.0/0
            except:
              - 169.254.0.0/16
              - 10.0.0.0/8
              - 172.16.0.0/12
              - 192.168.0.0/16
      ports:
        - {protocol: TCP, port: 443}
```

A stolen pod that reaches `169.254.169.254` may get the cloud rights of the node. The standard has no rules by host name. Cilium and Calico have their own for that. EKS Pod Identity uses `169.254.170.23`, so allow that address if you use it.

## Test it

```bash
kubectl -n shop run t --rm -it --restart=Never --image=busybox:1.37 --labels=app=other -- \
  nc -zv -w 3 db 5432        # must fail
kubectl -n shop run t --rm -it --restart=Never --image=busybox:1.37 --labels=app=backend -- \
  nc -zv -w 3 db 5432        # must work
```

Ports in a policy are the **container** ports, not the Service ports.

## Find namespaces without a policy

```bash
comm -23 <(kubectl get ns -o name | cut -d/ -f2 | sort) \
         <(kubectl get networkpolicy -A -o jsonpath='{range .items[*]}{.metadata.namespace}{"\n"}{end}' | sort -u)
```

## Limits

| Not covered | Use |
|---|---|
| Pods with `hostNetwork: true` | Host firewall |
| HTTP paths and methods | Cilium layer 7 rules, or a service mesh |
| Encryption between pods | WireGuard in the CNI, or mTLS in a mesh |
| Rules for the whole cluster that teams cannot change | Cluster-wide policies of Cilium or Calico |
