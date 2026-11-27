# K8D_3D_Simulator

Simulador 3D didático de um cluster Kubernetes, feito com Three.js em um único arquivo HTML.

## Como usar

**Online:** https://mbastida43.github.io/K8D_3D_Simulator/

Ou abra `cluster_kubernetes_3d_simulador.html` no navegador (precisa de internet para carregar Three.js e Tailwind via CDN).

- Arraste para girar, role o mouse para zoom, clique em qualquer componente para inspecionar.
- **Réplicas (1 a 6)** do Deployment `web`, com reconciliação do ReplicaSet.
- **Simular Falha Pod**: o pod cai e o controller-manager recria (self-healing).
- **Terminal kubectl** no chão do cluster: cada ação mostra o comando equivalente (`kubectl scale`, `kubectl delete pod`, `kubectl logs`, `kubectl get pods -n ...`).
- **Namespaces** de exemplo: `prod`, `monitoramento` e `kube-system`.
- **3 Services**: `web` (ClusterIP), `kube-dns` (ClusterIP, kube-system) e `node-exporter` (Headless, monitoramento).
- Botão **`docker ps -a`**: lista todos os containers dos nodes, inclusive os parados (Exited).
- Interface em **Português / English** (chave PT/EN no canto superior direito).
- Explodir camadas 3D (nodes → pods → containers), modos de visualização, câmeras rápidas e menu ON/OFF (tecla `M`).

## Licença

[MIT](LICENSE) © 2026 Marlon
