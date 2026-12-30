# Kubernetes networking

[Back to Networking](README.md)

Details for each object: [Service](../kubernetes/resources/service.md), [Ingress and Gateway API](../kubernetes/resources/ingress.md), [NetworkPolicy](../kubernetes/resources/network-policy.md).

## The model

- Every pod gets its own IP, and every pod can reach every other pod without NAT.
- Containers in one pod share `localhost`.
- A CNI plugin, such as Calico, Cilium or the AWS VPC CNI, makes this work.
- Pod IPs change on every restart. Always call a Service.

## Services

| Type | Reachable from |
| --- | --- |
| ClusterIP | Inside the cluster; the default |
| NodePort | Every node, on ports 30000–32767 |
| LoadBalancer | Outside, through a cloud load balancer |

Use ClusterIP for almost everything, and one shared entry point for outside traffic.

| Command | Use |
| --- | --- |
| `kubectl get svc -A` | All Services |
| `kubectl get pods -o wide` | Pod IPs and nodes |
| `kubectl get endpointslices -l kubernetes.io/service-name=NAME` | Pods behind a Service |
| `kubectl describe svc NAME` | Selector, ports, endpoints |
| `kubectl port-forward svc/NAME 8080:80` | Reach a Service from your laptop |

## Ingress and Gateway API

An Ingress is only a set of rules. Nothing happens without a controller that reads them.

| Command | Use |
| --- | --- |
| `kubectl get ingress -A` | Hosts and addresses |
| `kubectl get ingressclass` | Installed controllers |
| `kubectl describe ingress NAME` | Rules, backends, events |
| `kubectl get gateway,httproute -A` | Gateway API objects, if installed |

**ingress-nginx is retired.** The community project stopped in March 2026 and gets no more security fixes. Move to the Gateway API or another maintained controller. Check if you still run it:

```bash
kubectl get pods -A -l app.kubernetes.io/name=ingress-nginx
```

## DNS

Full name: `SERVICE.NAMESPACE.svc.cluster.local`

| From | Use |
| --- | --- |
| The same namespace | `payments` |
| Another namespace | `payments.prod` |

```bash
kubectl get pods -n kube-system -l k8s-app=kube-dns      # CoreDNS running?
kubectl logs -n kube-system -l k8s-app=kube-dns --tail=50
kubectl exec POD -- cat /etc/resolv.conf
```

- Scale CoreDNS with the cluster, or use NodeLocal DNSCache.
- For busy external names, add a dot at the end (`api.example.com.`) to skip the search list.

## Network policies

By default, every pod can reach every pod. Once a policy selects a pod, anything not allowed is blocked. The CNI must support policies, or they are silently ignored.

```yaml
# 1. block everything in the namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
---
# 2. allow DNS, or nothing resolves
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
      ports:
        - {protocol: UDP, port: 53}
        - {protocol: TCP, port: 53}
---
# 3. let backend pods into the database
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-from-backend
spec:
  podSelector:
    matchLabels: {app: db}
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: {app: backend}
      ports:
        - {protocol: TCP, port: 5432}
---
# 4. let backend pods out to the database
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: backend-to-db
spec:
  podSelector:
    matchLabels: {app: backend}
  policyTypes: [Egress]
  egress:
    - to:
        - podSelector:
            matchLabels: {app: db}
      ports:
        - {protocol: TCP, port: 5432}
```

With egress blocked too, you need both sides: rule 3 and rule 4. Try it in staging first.

## Runbook: a pod cannot reach a Service

Work from inside the calling pod. If its image has no tools, attach some:

```bash
kubectl debug -it POD --image=nicolaka/netshoot
```

```bash
# inside the pod
nslookup payments.prod                           # 1. DNS
curl -v --max-time 5 http://payments.prod        # 2. the Service
curl -v --max-time 5 http://POD_IP:8080          # 3. one pod directly
```

```bash
# from your laptop
kubectl get endpointslices -n prod -l kubernetes.io/service-name=payments
kubectl get svc payments -n prod -o jsonpath='{.spec.selector}{"\n"}{.spec.ports}{"\n"}'
kubectl get pods -n prod --show-labels
kubectl get networkpolicy -n prod
```

| Finding | Cause |
| --- | --- |
| Name does not resolve | Wrong namespace, or CoreDNS |
| No endpoints | Selector does not match the labels, or pods are not ready |
| Refused | Wrong `targetPort`, or the app listens on `127.0.0.1` |
| The pod works directly, the Service does not | Service ports or kube-proxy |
| Direct pod IP times out | Network policy or CNI |

## Runbook: new pods stay in ContainerCreating

On the AWS VPC CNI, the subnet or node may be out of IP addresses.

```bash
kubectl describe pod POD                         # look for "failed to assign an IP address"
aws ec2 describe-subnets --subnet-ids SUBNET_ID --query 'Subnets[].AvailableIpAddressCount'
```

Use larger subnets, or turn on prefix delegation.
