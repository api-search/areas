---
layout: area
slug: service-mesh
name: Service Mesh
description: Service mesh is a dedicated infrastructure layer for handling service-to-service communication in microservices architectures. It provides traffic management, mutual TLS security,…
area_url: https://service-mesh.apievangelist.com
area_host: service-mesh.apievangelist.com
icon: https://service-mesh.apievangelist.com/icon-thumb.png
provider_count: 36
providers:
- slug: amazon-vpc-lattice
  name: Amazon VPC Lattice
  description: Amazon VPC Lattice is an application networking service that consistently connects, monitors, and secures communications between your services, helping you to improve productivity so that your developers can focus on building features that matter to your business. It simplifies service-to-service c…
  api_count: 73
  score_band: exemplar
  score_composite: 77.5
  shared: 1
- slug: kong
  name: Kong
  description: Kong is the AI Connectivity Company. Its platform spans Kong Gateway (the open-source API gateway built on NGINX and Lua), Kong Konnect (the SaaS control plane), Kong AI Gateway (LLM, MCP, and agent-to-agent traffic governance with semantic caching, token budgeting, and prompt firewalls), Kong Agen…
  api_count: 2
  score_band: exemplar
  score_composite: 74.1
  shared: 1
- slug: calico
  name: Calico
  description: Calico is an open source networking and network security solution for containers, virtual machines, and native host-based workloads. Created and maintained by Tigera, it is the most widely adopted solution for container networking and security, powering over 8 million nodes daily across 166 countri…
  api_count: 1
  score_band: exemplar
  score_composite: 68.9
  shared: 1
- slug: google-cloud-service-mesh
  name: Google Cloud Service Mesh
  description: Google Cloud Service Mesh is Google's managed service mesh solution for GKE and supported GKE Enterprise environments, enabling secure, observable, and reliable communication between microservices. It provides a managed Istio control plane, Google Cloud-native service routing APIs, mTLS security, a…
  api_count: 4
  score_band: strong
  score_composite: 63.4
  shared: 1
- slug: solo-io
  name: Solo.io
  description: Solo.io is a cloud-native application-networking company founded in 2017 that builds enterprise and open-source API gateways, service mesh, and agentic-AI infrastructure. Its products include Kgateway Enterprise (formerly Gloo Gateway), an Envoy-powered Kubernetes Gateway API ingress and API gatewa…
  api_count: 5
  score_band: strong
  score_composite: 62.7
  shared: 1
- slug: gloo
  name: Gloo
  description: Gloo is Solo.io's family of open-source and enterprise API gateway, service mesh and developer portal products, built on Envoy Proxy and Istio and delivered as software the customer runs in their own Kubernetes clusters rather than as a hosted SaaS. Gloo Edge and Gloo Gateway provide ingress, advan…
  api_count: 4
  score_band: strong
  score_composite: 61.3
  shared: 1
- slug: google-anthos
  name: Google Anthos
  description: Google Anthos is a managed application platform that extends Google Cloud services and engineering practices to hybrid and multi-cloud environments. Built on Kubernetes, Anthos enables consistent development and operations across on-premises data centers, Google Cloud, and other public clouds like…
  api_count: 2
  score_band: strong
  score_composite: 58.2
  shared: 1
- slug: buoyant
  name: Buoyant
  description: Buoyant is the creator of Linkerd, the CNCF-graduated service mesh for Kubernetes. Linkerd provides zero-trust security via mutual TLS, ultra-high availability with automated failover, and observability for microservices including AI/LLM workloads. Buoyant Enterprise Linkerd adds enterprise feature…
  api_count: 3
  score_band: developing
  score_composite: 52.4
  shared: 1
- slug: gloo-mesh
  name: Gloo Mesh
  description: Gloo Mesh is Solo.io's enterprise service mesh management platform, built on Istio and shipped as Kubernetes software you run in your own clusters. It provides multi-cluster and multi-mesh traffic management, security policy enforcement, workload identity and observability, with a management plane…
  api_count: 2
  score_band: developing
  score_composite: 51.6
  shared: 1
- slug: isovalent
  name: Isovalent
  description: Isovalent is the company founded in 2017 by the creators of Cilium, the eBPF-based networking, security, and observability platform for Kubernetes and cloud-native infrastructure. Isovalent builds and maintains the open source Cilium project (a CNCF graduated project), the Hubble observability laye…
  api_count: 2
  score_band: developing
  score_composite: 49.5
  shared: 1
- slug: envoy-gateway
  name: Envoy Gateway
  description: Envoy Gateway is a CNCF project that manages Envoy Proxy as a standalone or Kubernetes-based application gateway. It implements the Kubernetes Gateway API and extends it with its own API group, gateway.envoyproxy.io, whose eight Custom Resource Definitions cover infrastructure shape, client and bac…
  api_count: 3
  score_band: developing
  score_composite: 43.9
  shared: 1
- slug: apache-dubbo
  name: Apache Dubbo
  description: Apache Dubbo is a high-performance, Java-based open-source RPC framework that provides service discovery, traffic management, and observability capabilities for building enterprise-level microservices. It supports multiple protocols including Triple (gRPC-compatible), Dubbo, and REST, with SDKs for…
  api_count: 1
  score_band: developing
  score_composite: 43.6
  shared: 1
- slug: tripo-ai
  name: Tripo AI
  description: Tripo AI (VAST AI Research) is an AI 3D content platform that converts text, images, and multi-view photographs into production-ready 3D assets. The platform exposes a REST API at api.tripo3d.ai that orchestrates a unified "task" abstraction across text-to-3D, image-to-3D, multi-view-to-3D, AI text…
  api_count: 10
  score_band: developing
  score_composite: 42.5
  shared: 1
- slug: instadash-io
  name: Instadash
  description: Instadash provides a hosted data surface for AI agents, offering ingestion APIs that allow developers to feed structured data such as housing, financial, climate, and sensor information into a mesh network. The platform supports real‑time indexing, routing, and joining of data streams, enabling age…
  api_count: 2
  score_band: developing
  score_composite: 42.4
  shared: 1
- slug: kuma
  name: Kuma
  description: Kuma is a platform-agnostic open-source service mesh built on top of Envoy proxy. It provides universal connectivity, security, and observability for services and microservices running on any infrastructure including Kubernetes and VMs.
  api_count: 1
  score_band: developing
  score_composite: 42.1
  shared: 1
- slug: tetrate
  name: Tetrate
  description: Tetrate is an enterprise service mesh company that provides Tetrate Service Bridge (TSB), a multi-cluster, multi-cloud service mesh management platform built on Istio and Envoy Proxy. Tetrate offers management APIs for traffic, security, and observability across distributed microservice environment…
  api_count: 1
  score_band: developing
  score_composite: 39.7
  shared: 1
- slug: envoy-proxy
  name: Envoy Proxy
  description: Envoy Proxy is an open-source edge and service proxy that is designed for cloud-native applications. It acts as a gateway for all incoming and outgoing traffic within a microservices architecture, providing functionalities such as load balancing, service discovery, encryption, authentication, and o…
  api_count: 2
  score_band: thin
  score_composite: 38.9
  shared: 1
- slug: consul
  name: HashiCorp Consul
  description: HashiCorp Consul is a distributed, highly available service-networking control plane that automates network configuration, discovers services, enables secure service-to-service communication, and exposes a strongly consistent key/value store. The Consul HTTP API is a REST + JSON service exposed by…
  api_count: 1
  score_band: thin
  score_composite: 38.5
  shared: 1
- slug: linkerd
  name: Linkerd
  description: Service mesh without the mess. Linkerd adds security, observability, and reliability to any Kubernetes cluster without the complexity of bloat of other meshes.
  api_count: 3
  score_band: thin
  score_composite: 38.4
  shared: 1
- slug: vmware-tanzu
  name: VMware Tanzu
  description: VMware Tanzu (now part of Broadcom) is a portfolio of products for modernizing applications and infrastructure with a common approach to building, running, and managing Kubernetes across multi-cloud environments. Key APIs include the Tanzu Service Mesh REST API for cluster and global namespace mana…
  api_count: 2
  score_band: thin
  score_composite: 36.8
  shared: 1
- slug: apiclarity
  name: APIClarity
  description: APIClarity is an open source (Apache-2.0) API security and observability tool that captures API traffic in a Kubernetes environment, reconstructs OpenAPI specifications from what it observes, and detects shadow APIs, zombie APIs, specification drift and broken function-level authorization. It integ…
  api_count: 12
  score_band: thin
  score_composite: 36.7
  shared: 1
- slug: istio
  name: Istio
  description: Istio is an open-source service mesh platform that provides a comprehensive solution for managing, securing, and monitoring microservices in a distributed system. It acts as a middle layer between services, handling communication, routing, and load balancing, as well as providing visibility into th…
  api_count: 3
  score_band: thin
  score_composite: 36.4
  shared: 1
- slug: consul-connect
  name: Consul Connect
  description: Consul Connect is the service mesh subsystem of HashiCorp Consul. Connect provides service identity, mTLS, traffic authorization via intentions, and L7 traffic management through Envoy sidecar proxies. Consul Connect ships with a built-in certificate authority that can also be backed by Vault or ex…
  api_count: 1
  score_band: thin
  score_composite: 35.1
  shared: 1
- slug: ambient-mesh
  name: Ambient Mesh
  description: Ambient Mesh is a sidecar-less service mesh architecture built on Istio that simplifies microservices communication, enhances zero-trust security, and improves observability without requiring sidecar proxy injection. It uses a shared per-node proxy (ztunnel) for zero-trust security and optional way…
  api_count: 1
  score_band: thin
  score_composite: 33.7
  shared: 1
- slug: traefik-mesh
  name: Traefik Mesh
  description: Traefik Mesh (formerly Maesh) is a lightweight, non-invasive service mesh built on top of Traefik Proxy for Kubernetes. It provides automatic traffic management, observability, and security for microservices without requiring sidecar containers. Traefik Mesh is compliant with the Service Mesh Inter…
  api_count: 1
  score_band: thin
  score_composite: 32.4
  shared: 1
- slug: meshery
  name: Meshery
  description: Meshery is the cloud native manager for Kubernetes and cloud native infrastructure. It is an extensible, self-service engineering platform that enables collaborative design, lifecycle and performance management of cloud native applications and infrastructure. Meshery exposes REST and GraphQL APIs f…
  api_count: 0
  score_band: thin
  score_composite: 30.6
  shared: 1
- slug: pubmed
  name: PubMed
  description: NCBI PubMed is the primary biomedical literature database providing free access to over 35 million citations and abstracts from life science journals and online books. The Entrez Programming Utilities (E-utilities) REST API enables programmatic searching, retrieval, and linking of citations, articl…
  api_count: 1
  score_band: thin
  score_composite: 29.6
  shared: 1
- slug: maneratech-com
  name: Manera Technologies
  description: Manera Technologies provides a sovereign intelligence mesh platform that replaces multiple enterprise tools such as Bloomberg, CrowdStrike, Wiz, Westlaw, CoStar and Mergermarket. It offers composite flagship applications for cyber security, treasury, strategy, legal, real estate, and decision intel…
  api_count: 1
  score_band: thin
  score_composite: 26.7
  shared: 1
- slug: mosn
  name: MOSN
  description: MOSN (Modular Open Smart Network) is a cloud-native network proxy written in Go, open-sourced by Ant Group. It serves as a Service Mesh data plane and can function as L4/L7 load balancer, API gateway, and cloud-native ingress, with multi-protocol support including HTTP/1.1, HTTP/2, and gRPC.
  api_count: 2
  score_band: emerging
  score_composite: 23.3
  shared: 1
- slug: open-service-mesh
  name: Open Service Mesh
  description: Open Service Mesh (OSM) is a lightweight, extensible, cloud native service mesh built on Envoy and the Service Mesh Interface (SMI) specification. OSM provides traffic shifting, mutual TLS, access control, observability, and automatic sidecar injection for Kubernetes-based microservices. The projec…
  api_count: 1
  score_band: emerging
  score_composite: 22.0
  shared: 1
provider_slugs:
- amazon-vpc-lattice
- kong
- calico
- google-cloud-service-mesh
- solo-io
- gloo
- google-anthos
- buoyant
- gloo-mesh
- isovalent
- envoy-gateway
- apache-dubbo
- tripo-ai
- instadash-io
- kuma
- tetrate
- envoy-proxy
- consul
- linkerd
- vmware-tanzu
- apiclarity
- istio
- consul-connect
- ambient-mesh
- traefik-mesh
- meshery
- pubmed
- maneratech-com
- mosn
- open-service-mesh
- getenroute
- greymatter
- merbridge
- nginx-service-mesh
- octarine
- mobimesh-inpiazza
related:
- slug: microservices
  name: Microservices
  shared: 4
- slug: gateway
  name: Gateway
  shared: 2
- slug: portal
  name: Portal
  shared: 2
- slug: api-proxies
  name: API Proxies
  shared: 1
- slug: containers
  name: Containers
  shared: 1
- slug: management
  name: Management
  shared: 1
overview: 'Service Mesh is one of the API Evangelist areas on the [APIs.io](https://apis.io/) network — a focused corner of the API landscape. The full area lives at [service-mesh.apievangelist.com](https://service-mesh.apievangelist.com).


  30 providers on the network work in this area, including Amazon VPC Lattice, Kong, Calico, Google Cloud Service Mesh, Solo.io, Gloo, and 24 more — each links out to that provider''s APIs, schemas, and governance artifacts.


  Related areas: Microservices, Gateway, Portal, and API Proxies. Browse every area at [areas.apis.io](https://apis.io/areas/).'
terms: []
---
