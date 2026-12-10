# 12 · Operaciones

Tareas del día a día. Este tema crece con cada fase.

## Disponible ya

- Volver a aplicar la configuración de los nodos: `make prepare` (idempotente, ver [04/04](../04-ansible/04-preparar-los-nodos.md)).
- Comprobar el estado de los nodos: `make validate`.
- Comprobar temperatura y alimentación: [01/04](../01-hardware/04-alimentacion-y-refrigeracion.md#comprobación).
- Reconstruir un nodo desde cero: reflashear la SD y `make prepare LIMIT=<nodo>`.
- Comprobación rápida del clúster: `make cluster-check`.
- Cambiar reservas o tier de un nodo: edita su `host_vars` y `make k3s LIMIT=<nodo>` ([05/04](../05-kubernetes-k3s/04-etiquetas-y-reservas.md)).
- Actualizar K3s: comprueba la compatibilidad con Cilium, cambia `k3s_version` y `make k3s`. El playbook
  actualiza primero el server y luego los agents.
- Actualizar Cilium: cambia `version` en su HelmRelease y haz push ([07/04](../07-gitops-flux/04-flux-adopta-cilium.md)).
- Cualquier cambio dentro del clúster: commit y push; `make flux-reconcile` para no esperar ([07/07](../07-gitops-flux/07-flujo-de-trabajo.md)).
- Ver qué está aplicando Flux: `make flux-status`; interfaz web: `make headlamp`.
- Empezar el clúster de cero: `make k3s-uninstall` y `make k3s`.
- Antes de hacer push: `make ci` ejecuta lo mismo que el CI de GitHub (lint, enlaces, secretos sin cifrar y
  `make k8s-check`, que construye y valida `kubernetes/` sin clúster). El CI corre en cada push y cada PR.

## Índice previsto

1. Apagar y encender el clúster en orden (fase 2)
2. Actualizar el sistema operativo nodo a nodo sin cortar servicio (`kubectl drain`)
3. Actualizar K3s con más detalle: drenar nodos, orden, vuelta atrás
4. Actualizaciones automáticas de versiones con Renovate
5. Restaurar desde copia (fase 4)
6. Guía de diagnóstico: de "no funciona" a la causa

## Lo que enseña un clúster de producción

El índice de arriba se prepara con un caso real, de un clúster kubeadm baremetal con Cilium sin
kube-proxy y Longhorn, en el
[caso 0001 de platform-casebook](https://github.com/teo-devops/platform-casebook/blob/main/docs/cases/0001-scale-in-and-cp-only-upgrade/README.md). Tres
ideas sirven tal cual aquí:

- **Primero se mueven los datos, después los pods.** Con Longhorn (tema 08), antes de `kubectl drain`
  hay que evacuar las réplicas del nodo y esperar a que queden en cero. Si drenas primero, los
  volúmenes se quedan con una copia hasta que se reconstruyen
  ([runbook](https://github.com/teo-devops/platform-casebook/blob/main/docs/runbooks/k8s-scale-in-replicated-storage.md)).
- **Desfase de versiones.** El kubelet puede ir hasta tres versiones menores por detrás del
  apiserver. K3s actualiza server y agents juntos, así que aquí no hace falta usarlo, pero explica
  por qué el orden es server primero.
- **Lo que quitaste a propósito puede volver.** En kubeadm ≥1.32, `upgrade apply` reinstala
  kube-proxy aunque Cilium lo sustituya. En K3s, kube-proxy va dentro del propio binario y se apaga con
  `disable-kube-proxy: true` en su configuración (tema 06). Después de cada actualización, en cada
  nodo, `sudo iptables-save | grep -c KUBE-SVC` tiene que dar `0`. El
  [laboratorio en kind](https://github.com/teo-devops/platform-casebook/blob/main/docs/labs/kubeadm-cp-only-upgrade.md) lo reproduce en 15 minutos.

Para las actualizaciones automáticas de K3s, el estándar es el **system-upgrade-controller** de
Rancher: planes declarativos que se pueden gestionar con Flux, con `concurrency: 1` y drain por nodo.

Anterior tema: [11 · Service mesh](../11-service-mesh/README.md) · Volver al [inicio](../README.md)
