# K8D_3D_Simulator

Simulador 3D didático de um cluster Kubernetes, feito com Three.js em um único arquivo HTML.

## Como usar

Abra `cluster_kubernetes_3d_simulador.html` no navegador (precisa de internet para carregar Three.js e Tailwind via CDN).

- Arraste para girar, role o mouse para zoom, clique em qualquer componente para inspecionar.
- **Réplicas (1 a 6)** do Deployment `web`, com reconciliação do ReplicaSet.
- **Simular Falha Pod**: o pod cai e o controller-manager recria (self-healing).
- **Terminal kubectl** no chão do cluster: cada ação mostra o comando equivalente (`kubectl scale`, `kubectl delete pod`, `kubectl logs`, `kubectl get pods -n ...`).
- **Namespaces** de exemplo: `producao`, `monitoramento` e `kube-system`.
- Interface em **Português / English** (chave PT/EN no canto superior direito).
- Explodir camadas 3D (nodes → pods → containers), modos de visualização, câmeras rápidas e menu ON/OFF (tecla `M`).

## Licença

[MIT](LICENSE) © 2026 Marlon
