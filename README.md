# KCNA Exam Companion: Your Path to Kubernetes Certification

A free, self-paced study guide for the Kubernetes and Cloud Native Associate (KCNA) exam.

Built by Ahmed Muhi (👋 hi!), a cloud native practitioner who wanted a better, focused way to prepare—and is now sharing it openly to help others succeed.

---

## 🎯 What This Is

The roadmap groups articles and hands-on exercises by exam domain. The guide is still in progress. Each domain lists topics you’ll need to study elsewhere.

---

## 📊 KCNA Exam Summary

| **Feature**           | **Details**                                           |
|----------------------|-------------------------------------------------------|
| Exam Name            | Kubernetes and Cloud Native Associate (KCNA)         |
| Format               | Online, Proctored, Multiple-Choice                   |
| Duration             | 90 minutes                                           |
| Number of Questions  | ~60 questions                                        |
| Passing Score        | 75%                                                  |
| Cost                 | $250 USD (includes 1 free retake)                    |
| Level                | Conceptual, foundational                             |
| CLI Knowledge        | Minimal (basic `kubectl` awareness is enough)        |
| Career Impact        | Entry-level positions, DevOps teams, Platform teams  |

📄 [Official Exam Site](https://training.linuxfoundation.org/certification/kubernetes-cloud-native-associate/)  
📄 [Official Curriculum PDF](https://github.com/cncf/curriculum/blob/main/KCNA_Curriculum.pdf)

---

## 🗺️ Your Learning Journey

Plan for **25–30 hours** of study. The exam weights come from the [CNCF curriculum](https://github.com/cncf/curriculum/blob/main/kcna/README.md). The hours are suggestions. Spend more time on the topics you find difficult.

| Exam domain | Exam weight | Suggested study time |
|---|---:|---:|
| Kubernetes Fundamentals | 44% | 11–13 hours |
| Container Orchestration | 28% | 7–8 hours |
| Cloud Native Application Delivery | 16% | 4–5 hours |
| Cloud Native Architecture | 12% | 3–4 hours |

---

## 📘 Study Roadmap

Start with [Introduction to Cloud Native Computing](./lessons/01-introduction-to-cloud-native.md). Its 30 minutes count toward Cloud Native Architecture. Then work through the four domains below. Use the links for each domain, then review the topics under **Still to cover**.

### 1. Kubernetes Fundamentals (44%)

Start with a container image. Follow it into a Pod and see how Kubernetes keeps the right number of Pods running.

- [Docker basics](https://iamachs.com/blog/docker/part-1-introduction-to-docker-core-concepts)
- [How Docker works](https://iamachs.com/blog/docker/part-2-understanding-docker-architecture)
- [Build your first Docker image](https://iamachs.com/blog/docker/part-3-creating-your-first-docker-image)
- [How containerd and CRI-O run containers](https://iamachs.com/blog/docker/part-6-understanding-containerd-and-cri-o)
- [Introduction to Kubernetes](https://iamachs.com/blog/kubernetes/part-1-introduction-journey-begins)
- [Understanding Pods](https://iamachs.com/blog/kubernetes/part-2-pods-building-blocks)
- [Understanding ReplicaSets](https://iamachs.com/blog/kubernetes/part-3-understanding-replicasets)

**Still to cover**

- Cluster administration, control plane components and the Kubernetes API
- Namespaces, ConfigMaps and Secrets
- How the scheduler assigns Pods to nodes

### 2. Container Orchestration (28%)

Trace a request from a Service to a Pod. Work out what can block the connection and what happens to stored data when a container stops.

- [Docker networking](https://iamachs.com/blog/docker/part-4-networking-fundamentals-for-containers)
- [Docker volumes and storage](https://iamachs.com/blog/docker/part-5-understanding-docker-storage-and-volumes)
- [Kubernetes networking, CNI and overlays](https://iamachs.com/blog/kubernetes-networking/part-1-demystifying-kubernetes-networking)
- [How Kubernetes Services find Pods](https://iamachs.com/blog/kubernetes/part-4-kubernetes-services)
- [Kubernetes network policies](https://iamachs.com/blog/kubernetes-networking/part-2-network-policies)

**Still to cover**

- Kubernetes security, including service accounts and role-based access control
- Troubleshooting a Service that cannot reach its Pods
- Persistent volumes and claims in Kubernetes

### 3. Cloud Native Application Delivery (16%)

Follow a release from a change in Git to a running application. Learn how to roll back a Deployment and how a GitOps controller responds to changes in the cluster.

- [Kubernetes Deployments, rollouts and rollbacks](https://iamachs.com/blog/kubernetes/part-6-kubernetes-deployments)
- [GitOps Day 1 — What really is GitOps?](https://github.com/ahmedmuhi/GitOps-Days/blob/main/Day-1-What-really-is-GitOps.md)
- [GitOps Day 2 — Build a self-healing system with Flux](https://github.com/ahmedmuhi/GitOps-Days/blob/main/Day-2-Building-Your-First-Self-Healing-System.md)

**Still to cover**

- Continuous integration, continuous delivery and continuous deployment
- Debugging a failed rollout using Pod events and application logs

### 4. Cloud Native Architecture (12%)

Read the [CNCF definition of cloud native](https://github.com/cncf/toc/blob/main/DEFINITION.md). Think about how teams build and operate these systems and how they know when something goes wrong.

**Still to cover**

- Observability and monitoring, including metrics, logs, traces and Prometheus
- Cloud native principles and how projects fit into the CNCF ecosystem
- How the cloud native community collaborates on open source projects

---

## 🛠️ Basic Tools Awareness

You don't need to master the terminal — just understand what these common `kubectl` commands do.

| Command                | Purpose                          | Exam Relevance |
|------------------------|----------------------------------|----------------|
| `kubectl get`         | View resources like pods, svc    | High           |
| `kubectl describe`    | Inspect details of objects       | Medium         |
| `kubectl apply -f`    | Apply config files (YAML)        | High           |
| `kubectl delete`      | Remove objects                   | Low            |
| `kubectl logs`        | View app logs                    | Medium         |

📄 [Kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)

---

## 📝 Practice Questions (Coming Soon)

A KCNA-style question bank is coming. It will include:
- Scenario-based questions
- Concept checks per domain
- Answers with explanations

For now, check:
- Linux Foundation's official companion course (if bundled with exam)

---

## 🎯 Real-World Applications

The knowledge you'll gain studying for KCNA applies directly to roles such as:
- **Junior DevOps Engineer** - Understanding containerization and deployment workflows
- **Cloud Support Specialist** - Troubleshooting basic Kubernetes issues
- **Platform Team Member** - Contributing to infrastructure decisions
- **Developer** - Working effectively with Kubernetes-based environments

Many organizations now consider KCNA a valuable credential for entry-level cloud native positions.

---

## 👥 Join the Community

Learning is better together! Connect with fellow KCNA candidates:
- **Kubernetes**: [Kubernetes Slack](https://slack.k8s.io/)
- **CNCF**: [CNCF Slack](https://slack.cncf.io/) - Join the #kubernetes-novice channel
- **Study Group**: Share your progress on Twitter with #KCNAStudy

---

## 🎁 Go Deeper

For extra practice, explore service meshes, autoscaling, serverless computing and cost management. These two articles show how Cilium handles networking and observability in Kubernetes.

- [Securing AKS with Cilium](https://iamachs.com/blog/kubernetes-networking/part-4-aks-cilium-star-wars-demo)
- [eBPF, Cilium, and Observability](https://iamachs.com/blog/kubernetes-networking/part-3-supercharge-with-cilium-ebpf)

---

## 🤝 Contributing

Found an error or have a suggestion? [Open an issue](https://github.com/ahmedmuhi/kcna-study-guide/issues/new) and tell us which section you mean. We don’t accept external pull requests.

---

## 📄 License

MIT – remix, adapt, and share freely to support more learners.

---

## ✉️ Connect

Say hi or ask a question:  
📫 [@ahmedmuhi01](https://x.com/ahmedmuhi01) | 🌐 [iamachs.com](https://iamachs.com)
