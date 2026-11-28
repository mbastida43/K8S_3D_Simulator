# K8S 3D Simulator

**Live demo / Demo online:** https://mbastida43.github.io/K8S_3D_Simulator/

**Kubernetes concepts:** https://mbastida43.github.io/K8S_3D_Simulator/concepts.html · 

**Conceitos do Kubernetes (PT):** https://mbastida43.github.io/K8S_3D_Simulator/conceitos.html

![K8S 3D Simulator](screenshot.png)

[English](#english) · [Português](#português)

---

## English

An interactive, educational 3D simulator of a Kubernetes cluster that runs entirely in the browser (a single HTML file built with Three.js). It turns the abstract architecture of Kubernetes into something you can see, rotate, click and break, and every action shows the matching `kubectl` command.

### Educational goal

Kubernetes is hard to learn because most of what happens is invisible: controllers reconcile state in loops, the scheduler places Pods, Services route traffic to Pods that keep changing, and namespaces split one cluster into separate spaces. This simulator makes those ideas visible, so students, teachers and teams can:

- **See the architecture.** Understand the role of each control plane component (kube-apiserver, etcd, scheduler, controller-manager, cloud-controller-manager) and each worker node component (kubelet, kube-proxy, Pods, containers, volumes).
- **Watch the desired state in action.** Change the number of replicas (1 to 6) and watch the ReplicaSet create or remove Pods across the two nodes until the real state matches the desired state.
- **Understand self-healing.** Simulate a Pod failure and follow the controller-manager noticing it and creating a new Pod.
- **Follow the network path.** Watch requests travel from Ingress to Service to kube-proxy to Pod, and compare three Service types: `web` (ClusterIP), `kube-dns` (ClusterIP in kube-system) and `node-exporter` (Headless).
- **Learn namespaces.** Example namespaces `prod`, `monitoring` and `kube-system` show how one cluster is split into separate spaces for names, permissions and quotas. Each Pod's base shows its namespace color.
- **Connect visuals to real commands.** A terminal on the cluster floor shows the equivalent command for each action (`kubectl scale`, `kubectl delete pod`, `kubectl describe pod`, `kubectl logs`, `kubectl get pods -n`, `kubectl get svc`, `docker ps -a`), so what students see turns into commands they can run on a real cluster.

### Features

- Drag to rotate 360°, scroll for a smooth zoom, click any component to inspect its role and live metrics.
- Pods are glass boxes with their containers inside: the app (`nginx`) and a sidecar (`log-agent`), each labeled.
- **Simulate Pod Failure**, **Live Traffic** and **Explode 3D Layers** (nodes, then Pods, then containers).
- **`docker ps -a`** button: lists every container on the nodes, including stopped ones (`Exited`).
- Consistent colors by object type (control plane, network, storage, kubelet, Pod, app, sidecar, alert), with a legend.
- View modes, quick cameras (overview, control plane, workers, containers, terminal) and ON/OFF switches for the title, data card and menu (`M` key).
- **Português / English** switch for the whole interface.

### How to use

Open the live demo above, or open `cluster_kubernetes_3d_simulador.html` in any modern browser. An internet connection is needed to load Three.js and Tailwind from a CDN.

> This is a teaching model, not a real cluster: metrics, logs and command outputs are simulated to illustrate how Kubernetes behaves.

---

## Português

Um simulador 3D interativo e didático de um cluster Kubernetes que roda inteiramente no navegador (um único arquivo HTML feito com Three.js). Ele transforma a arquitetura abstrata do Kubernetes em algo que você pode ver, girar, clicar e quebrar, e cada ação mostra o comando `kubectl` equivalente.

### Objetivo didático

Kubernetes é difícil de aprender porque quase tudo o que acontece é invisível: controllers reconciliam o estado em loops, o scheduler decide onde cada Pod roda, os Services encaminham tráfego para Pods que mudam o tempo todo e os namespaces dividem um cluster em espaços separados. O simulador deixa essas ideias visíveis para que alunos, professores e equipes possam:

- **Ver a arquitetura.** Entender o papel de cada componente do control plane (kube-apiserver, etcd, scheduler, controller-manager, cloud-controller-manager) e de cada componente do worker node (kubelet, kube-proxy, Pods, containers, volumes).
- **Ver o estado desejado em ação.** Mudar o número de réplicas (de 1 a 6) e acompanhar o ReplicaSet criando ou removendo Pods nos dois nodes até o estado real ficar igual ao desejado.
- **Entender o self-healing.** Simular a falha de um Pod e acompanhar o controller-manager percebendo a falha e criando um Pod novo.
- **Seguir o caminho da rede.** Ver as requisições indo do Ingress ao Service, ao kube-proxy e ao Pod, e comparar três tipos de Service: `web` (ClusterIP), `kube-dns` (ClusterIP no kube-system) e `node-exporter` (Headless).
- **Aprender namespaces.** Os namespaces de exemplo `prod`, `monitoramento` e `kube-system` mostram como um cluster é dividido em espaços separados de nomes, permissões e quotas. A base de cada Pod tem a cor do seu namespace.
- **Ligar o visual aos comandos reais.** Um terminal no chão do cluster mostra o comando equivalente a cada ação (`kubectl scale`, `kubectl delete pod`, `kubectl describe pod`, `kubectl logs`, `kubectl get pods -n`, `kubectl get svc`, `docker ps -a`), para que o que o aluno vê vire um comando que ele pode rodar num cluster de verdade.

### Funcionalidades

- Arraste para girar 360°, role para um zoom suave e clique em qualquer componente para ver sua função e métricas ao vivo.
- Os Pods são caixas de vidro com seus containers dentro: a aplicação (`nginx`) e um sidecar (`log-agent`), cada um com o nome em cima.
- **Simular Falha Pod**, **Tráfego Live** e **Explodir Camadas 3D** (nodes, depois Pods, depois containers).
- Botão **`docker ps -a`**: lista todos os containers dos nodes, inclusive os parados (`Exited`).
- Cores padronizadas por tipo de objeto (control plane, rede, storage, kubelet, Pod, app, sidecar, alerta), com legenda.
- Modos de visualização, câmeras rápidas (visão geral, control plane, workers, containers, terminal) e chaves ON/OFF para o título, o cartão de dados e o menu (tecla `M`).
- Chave **Português / English** que troca o idioma de toda a interface.

### Como usar

Abra a demo online acima, ou abra `cluster_kubernetes_3d_simulador.html` em qualquer navegador moderno. É preciso internet para carregar Three.js e Tailwind via CDN.

> É um modelo didático, não um cluster real: métricas, logs e saídas de comandos são simulados para ilustrar o comportamento do Kubernetes.

---

## License / Licença

[MIT](LICENSE) © 2026 Marlon
