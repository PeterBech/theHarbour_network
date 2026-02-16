# theHarbour_network

Dette repository indeholder manifest-filer til en lille **HA DNS/Network stack** i et k3s Kubernetes-cluster. Stacken består af:

- **Unbound**: En caching DNS-server, kørende på alle worker-noder via DaemonSet.
- **Pi-hole**: En DNS-ad blocker, kørende som Deployment med 2 replicas.

Formålet er at have et **internt DNS-system**, som kan bruges f.eks. af et VPN eller interne services, med HA på tværs af worker-noder.

---

## Indhold

| Fil | Beskrivelse |
|-----|------------|
| `unbound-daemonset.yaml` | DaemonSet der kører Unbound på alle worker-noder. |
| `unbound-service.yaml` | ClusterIP service for Unbound DNS (TCP/UDP 53). |
| `pihole-deployment.yaml` | Deployment med 2 Pi-hole replicas. |
| `pihole-service.yaml` | ClusterIP service for Pi-hole DNS og Web UI. |

---

## Deployment

1. Sørg for at din kubeconfig peger på k3s clusteret:
```bash
export KUBECONFIG=~/theHarbour_ansible/kubeconfigs/harbour-lighthouse-kubeconfig
```

2. Deploy Unbound:
```bash
kubectl apply -f unbound-daemonset.yaml
kubectl apply -f unbound-service.yaml
```

3. Deploy Pi-hole:
```bash
kubectl apply -f pihole-deployment.yaml
kubectl apply -f pihole-service.yaml
```

4. Tjek at alle pods kører:
```bash
kubectl get pods -o wide
kubectl get svc
```

5. Test DNS resolution fra en test-pod:
```bash
kubectl run -it --rm test-dns --image=busybox --restart=Never
# inde i pod:
nslookup google.com pihole.default.svc.cluster.local
```

---

## Fjerne stacken

Hvis du vil rydde op, kan du bruge:

```bash
kubectl delete -f pihole-deployment.yaml
kubectl delete -f pihole-service.yaml
kubectl delete -f unbound-daemonset.yaml
kubectl delete -f unbound-service.yaml
```

---

## Notes

- **NodeSelector**: Alle pods er sat til `node-role.kubernetes.io/worker: "true"` for kun at køre på worker-noder.  
- **Secrets**: Pi-hole bruger environment variables `ADMINACCOUNT` og `WEBPASSWORD` via `pihole-secret`. Sørg for at oprette den før deployment:
```bash
kubectl create secret generic pihole-secret \
  --from-literal=ADMINNAME=<admin> \
  --from-literal=WEBPASSWORD=<password>
```

- **ClusterIP services**:  
  - Unbound: `ClusterIP` 53/TCP og 53/UDP  
  - Pi-hole: `ClusterIP` 53/TCP, 53/UDP og 80/TCP (web UI)

- Hvis du senere vil tilgå Pi-hole fra LAN/WAN, kan man overveje en **LoadBalancer service** via MetalLB.

---

## Ressourcer / Læsning

- [Kubernetes Services](https://kubernetes.io/docs/concepts/services-networking/service/)  
- [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)  
- [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)  
- [Pi-hole Docker](https://hub.docker.com/r/pihole/pihole)  
- [Unbound Docker](https://hub.docker.com/r/mvance/unbound)  
- [K3s Official Docs](https://rancher.com/docs/k3s/latest/en/)  
- [Kubernetes DNS / CoreDNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)