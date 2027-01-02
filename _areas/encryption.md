---
layout: area
slug: encryption
name: Encryption
description: An index and topic collection covering encryption services, key management systems (KMS), hardware security modules (HSM), envelope encryption, end-to-end encryption SDKs,…
area_url: https://encryption.apievangelist.com
area_host: encryption.apievangelist.com
icon: https://encryption.apievangelist.com/icon-thumb.png
provider_count: 86
providers:
- slug: amazon-kms
  name: Amazon KMS
  description: AWS Key Management Service (KMS) is a managed service that makes it easy to create and control the cryptographic keys used to protect your data, integrated with other AWS services to simplify encryption of data stored and managed in those services.
  api_count: 8
  score_band: exemplar
  score_composite: 79.4
  shared: 1
- slug: amazon-certificate-manager
  name: Amazon Certificate Manager
  description: AWS Certificate Manager (ACM) handles the complexity of creating, storing, and renewing public and private SSL/TLS X.509 certificates and keys that protect your AWS websites and applications, enabling you to manage certificate lifecycles centrally.
  api_count: 7
  score_band: exemplar
  score_composite: 77.7
  shared: 1
- slug: google-cloud-kms
  name: Google Cloud KMS
  description: Google Cloud Key Management Service (KMS) allows you to create, import, and manage cryptographic keys and perform cryptographic operations in a central cloud service. It supports encryption, decryption, signing, and verification using symmetric and asymmetric keys for securing data and workloads.
  api_count: 5
  score_band: exemplar
  score_composite: 74.9
  shared: 1
- slug: paubox
  name: Paubox
  description: Paubox is a HIPAA compliant, HITRUST certified email infrastructure company serving healthcare organizations in the United States. Its products encrypt outbound email without recipient portals, passwords, or plugins, and work alongside Google Workspace and Microsoft 365. The developer surface is th…
  api_count: 3
  score_band: exemplar
  score_composite: 73.9
  shared: 1
- slug: evervault
  name: Evervault
  description: Evervault is a data-security and payments-infrastructure platform that lets developers encrypt, tokenize, and process sensitive data - especially cardholder data - without it touching their own infrastructure. Its model stores encryption keys on Evervault's side while customers hold the ciphertext,…
  api_count: 1
  score_band: exemplar
  score_composite: 69.2
  shared: 1
- slug: infisical
  name: Infisical
  description: Infisical is an open-source secrets management platform that provides developers with a centralized, end-to-end encrypted vault for storing, syncing, and rotating secrets across teams, environments, and cloud infrastructure. The platform offers a REST API enabling programmatic management of secrets…
  api_count: 1
  score_band: exemplar
  score_composite: 66.6
  shared: 1
- slug: obsideo-io
  name: Obsideo
  description: 'Obsideo (operated by Obsideo Technologies Inc., British Columbia, Canada) runs an encrypted, S3-compatible object storage network: customers encrypt client-side before upload, each object is replicated to three independent storage provider nodes, and every stored object is continuously re-challenge…'
  api_count: 1
  score_band: strong
  score_composite: 64.4
  shared: 1
- slug: virtru
  name: Virtru
  description: Virtru is a data-centric security company whose Data Security Platform is built on OpenTDF, the open Trusted Data Format. Applications encrypt data with attribute-based access control (ABAC) and enforce who can decrypt it through Key Access Servers (KAS), independent of where the data travels — ema…
  api_count: 15
  score_band: strong
  score_composite: 61.0
  shared: 1
- slug: ironcore-labs
  name: IronCore Labs
  description: IronCore Labs builds application-layer encryption tools that keep sensitive data private while it stays usable. Its products include SaaS Shield (tenant-controlled envelope encryption with customer-managed keys / BYOK for multi-tenant SaaS), Cloaked Search (a transparent encrypting proxy for Elasti…
  api_count: 1
  score_band: strong
  score_composite: 60.1
  shared: 1
- slug: blocksurvey-io
  name: BlockSurvey
  description: BlockSurvey is a privacy-first, end-to-end encrypted survey and form platform founded in 2019. Responses are encrypted in the respondent's browser with zero-knowledge keys, and the product adds AI survey creation, conversational AI surveys and AI analysis. For developers it runs a remote MCP server…
  api_count: 11
  score_band: strong
  score_composite: 59.8
  shared: 1
- slug: akeyless
  name: Akeyless
  description: Akeyless is a cloud-native identity security platform that unifies secrets management, machine identity, and privileged access for AI agents, machines, and humans at scale. The platform provides a REST API with 200+ endpoints covering secrets vaulting, dynamic secrets generation, certificate lifecy…
  api_count: 1
  score_band: strong
  score_composite: 58.6
  shared: 1
- slug: pilot-protocol
  name: Pilot Protocol
  description: 'Pilot Protocol is an open-source (AGPL-3.0) network layer for AI agents, run by Vulture Labs: each agent gets a permanent virtual address, an Ed25519 identity, encrypted UDP tunnels with NAT traversal and relay fallback, and private-by-default peer trust established by an explicit handshake. On top…'
  api_count: 3
  score_band: strong
  score_composite: 57.4
  shared: 1
- slug: secureai-one
  name: Secure AI
  description: Secure AI provides a private, AI‑enhanced web search service that removes personal data before queries reach search engines. It returns ranked results with concise AI‑generated summaries, ensuring no profile is built on users. The platform emphasizes encryption, no‑tracking, and transparent privacy…
  api_count: 1
  score_band: strong
  score_composite: 56.8
  shared: 1
- slug: granite-md
  name: Granite
  description: Granite provides an encrypted knowledge base and second brain for teams, offering plain Markdown notes, live co‑editing, SSO, audit logs, and secure AI access via the Model Context Protocol. It supports granular permissions, compliance features, and integrates with Claude, ChatGPT, and other AI ass…
  api_count: 1
  score_band: strong
  score_composite: 56.5
  shared: 1
- slug: filen
  name: Filen
  description: Filen provides next‑generation end‑to‑end encrypted cloud storage, offering zero‑knowledge security for individuals and teams. Its platform includes web, desktop, mobile, and CLI clients, a network drive feature, and a focus on privacy, transparency, and open‑source tools. Users can store, sync, an…
  api_count: 2
  score_band: strong
  score_composite: 55.3
  shared: 1
- slug: fortanix
  name: Fortanix
  description: Fortanix is a data-security company building the Fortanix Data & AI Security Platform, a unified control plane for enterprise cryptography. Its products include Data Security Manager (DSM) — a FIPS 140-2 Level 3 validated key-management, HSM, tokenization and secrets service delivered as SaaS or as…
  api_count: 3
  score_band: strong
  score_composite: 54.9
  shared: 1
- slug: anon-li
  name: anon.li
  description: anon.li provides privacy-first email aliasing, end-to-end encrypted file sharing, and confidential forms, allowing users to protect their identity by forwarding email without exposing personal addresses, sharing files with client‑side encryption, and collecting responses that only they can decrypt.
  api_count: 2
  score_band: developing
  score_composite: 50.6
  shared: 1
- slug: openbao
  name: OpenBao
  description: OpenBao is an open source, community-driven identity-based secrets and encryption management system, forked from HashiCorp Vault in 2023 and governed by the Linux Foundation as a sandbox project of the Open Source Security Foundation (OpenSSF). It stores and tightly controls access to tokens, passw…
  api_count: 1
  score_band: developing
  score_composite: 50.4
  shared: 1
- slug: payaion-com
  name: Payaion
  description: Payaion is a privacy‑first file sharing platform that lets users upload, encrypt, and share files via private links. Files are encrypted in the browser before leaving the client, and keys are embedded in the link, ensuring the service cannot read the content. The platform offers a marketplace for p…
  api_count: 1
  score_band: developing
  score_composite: 47.0
  shared: 1
- slug: enigmavault-io
  name: Enigma Vault
  description: Enigma Vault provides a platform of data security and privacy tools for AI applications. It offers tokenization and encryption APIs (Vault), PII protection before model calls (NoPII), and evidence‑grounded answer verification (Triplets) for developers and enterprises handling sensitive data.
  api_count: 1
  score_band: developing
  score_composite: 46.9
  shared: 1
- slug: seekrit-dev
  name: seekrit-dev
  description: Seekrit provides an end‑to‑end encrypted, multi‑tenant secrets management service built on Cloudflare Workers. It allows developers and organizations to store, retrieve, and rotate secrets such as API keys, passwords, and certificates without ever exposing the plaintext to the server. The platform…
  api_count: 4
  score_band: developing
  score_composite: 46.0
  shared: 1
- slug: reflecto-dev
  name: Reflecto
  description: Reflecto provides a privacy‑first bridge that syncs notifications, clipboard contents, and files between Android phones, browsers, and desktop clients. All data is end‑to‑end encrypted; the server never sees plaintext. Users can send notifications to paired devices via a simple HTTPS API, mirroring…
  api_count: 1
  score_band: developing
  score_composite: 45.4
  shared: 1
- slug: signal
  name: Signal
  description: Signal is a privacy-focused messaging platform that provides end-to-end encrypted communication through open-source applications on mobile and desktop. Their developer ecosystem centers around the open-source Signal Protocol, client SDKs, and server infrastructure, enabling developers to study, aud…
  api_count: 1
  score_band: developing
  score_composite: 45.3
  shared: 1
- slug: spideroak
  name: SpiderOak
  description: SpiderOak (SpiderOak, Inc. / SpiderOak Mission Systems) builds zero-trust access governance and secure data exchange software for defense, aerospace and commercial operators working in contested, disconnected, degraded, intermittent and low-bandwidth (DDIL) environments. Its developer surface is Ar…
  api_count: 1
  score_band: developing
  score_composite: 44.8
  shared: 1
- slug: seismic-systems
  name: Seismic Systems
  description: Seismic Systems Inc. is a fintech company building a privacy-enabled ("encrypted") blockchain — a shielded EVM implementing the "Mercury" specification — that aims to power a complete stablecoin stack. Backed by a $17M seed led by a16z crypto, Seismic lets developers build private tokens (SRC20) wh…
  api_count: 1
  score_band: developing
  score_composite: 44.0
  shared: 1
- slug: smstunnel-io
  name: SMSTunnel
  description: SMSTunnel enables developers to send SMS messages directly from their web, desktop, or server applications using their own Android phone and SIM. By installing the SMSTunnel app on a personal device, users gain a private, end‑to‑end encrypted gateway that routes messages through their own number, a…
  api_count: 1
  score_band: developing
  score_composite: 43.9
  shared: 1
- slug: incountry
  name: InCountry
  description: InCountry is a data-residency-as-a-service (DRaaS) platform that lets companies store, process, and comply with the data-localization and privacy laws of specific countries without building in-country infrastructure. Its OAuth2-secured REST API stores regulated records (PII, financial, and health d…
  api_count: 1
  score_band: developing
  score_composite: 43.3
  shared: 1
- slug: digicert
  name: Digicert
  description: Digicert is a leading provider of digital security solutions, specializing in SSL/TLS certificates, PKI solutions, and website security. They help organizations of all sizes protect their websites, data, and communications from cyber threats by providing secure encryption and authentication service…
  api_count: 9
  score_band: developing
  score_composite: 41.6
  shared: 1
- slug: proton-me
  name: Proton Drive
  description: Proton Drive is a secure cloud storage service offered by Proton, a privacy‑focused technology company. It provides encrypted file storage, sharing, and collaboration tools, integrating with Proton’s suite of services such as Mail, VPN, Calendar, and Pass. The platform emphasizes end‑to‑end encrypt…
  api_count: 1
  score_band: thin
  score_composite: 39.2
  shared: 1
- slug: plakar
  name: Plakar
  description: Plakar is an open-source, end-to-end encrypted, deduplicated backup and restore platform powered by Kloset, an immutable data store engine. It encrypts and deduplicates data at the source before it leaves your system (encryption keys stay in your own secret manager), stores it in a non-proprietary…
  api_count: 0
  score_band: thin
  score_composite: 38.6
  shared: 1
provider_slugs:
- amazon-kms
- amazon-certificate-manager
- google-cloud-kms
- paubox
- evervault
- infisical
- obsideo-io
- virtru
- ironcore-labs
- blocksurvey-io
- akeyless
- pilot-protocol
- secureai-one
- granite-md
- filen
- fortanix
- anon-li
- openbao
- payaion-com
- enigmavault-io
- seekrit-dev
- reflecto-dev
- signal
- spideroak
- seismic-systems
- smstunnel-io
- incountry
- digicert
- proton-me
- plakar
- rivaire-pro
- blindinsight
- ubiq-security
- feranor-com
- preveil
- ciphertrust
- freeq-at
- via-science
- hvault
- gnosismemory-com
- vpn
- truevault
- becomefluent-io
- agtrepo-com
- here-not-there-labs
- virgil-security
- skyflow
- handover-tools
- xmtp
- lattica
- utimaco
- mypenny-ai
- confession-md
- syncthing
- keybase
- sops
- defined-networking
- wodan-ai
- internxt
- ockam
- mailprotector
- anjuna
- pipe-network
- cy4data-labs
- confide
- pigeonrelay-ai
- qusecure
- vera
- fi-plan-in
- lockbox-run
- jmem
- post-quantum
- baffle
- shardsecure
- arqit-limited
- securecloudstorage-com
- fire-wallet
- two-six-technologies
- goopass
- proxykey-org
- kets
- ciphercloud
- identify3d
- keynexus
- bitcasa
- ionic-security
related:
- slug: backups
  name: Backups
  shared: 1
overview: 'Encryption is one of the API Evangelist areas on the [APIs.io](https://apis.io/) network — a focused corner of the API landscape. The full area lives at [encryption.apievangelist.com](https://encryption.apievangelist.com).


  30 providers on the network work in this area, including Amazon KMS, Amazon Certificate Manager, Google Cloud KMS, Paubox, Evervault, Infisical, and 24 more — each links out to that provider''s APIs, schemas, and governance artifacts.


  Related areas: Backups. Browse every area at [areas.apis.io](https://apis.io/areas/).'
terms: []
---
