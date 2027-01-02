---
layout: area
slug: caching
name: Caching
description: An index and topic collection covering API-accessible caching services, in-memory data stores, key-value caches, and edge/CDN cache APIs. Caching reduces latency, lowers backend…
area_url: https://caching.apievangelist.com
area_host: caching.apievangelist.com
icon: https://caching.apievangelist.com/icon-thumb.png
provider_count: 24
providers:
- slug: cloudflare
  name: Cloudflare
  description: Cloudflare is a connectivity cloud company whose global network makes everything connected to the Internet secure, private, fast, and reliable. It offers CDN, DNS, DDoS protection, WAF, and Zero Trust (Cloudflare One) security services alongside a developer platform for building on its edge, includ…
  api_count: 25
  score_band: exemplar
  score_composite: 89.9
  shared: 1
- slug: cloudfront
  name: CloudFront
  description: CloudFront is Amazon Web Services' content delivery network (CDN) for delivering data, video, applications, and APIs globally with low latency. This repository is the short-form profile for AWS CloudFront; the canonical AWS service profile lives at amazon-cloudfront in the API Evangelist Network. C…
  api_count: 34
  score_band: exemplar
  score_composite: 82.0
  shared: 1
- slug: microsoft-azure-cdn
  name: Microsoft Azure Cdn
  description: Azure Content Delivery Network (CDN) caches static web content at strategically placed edge locations to deliver it to users with maximum throughput and minimum latency. The product is operated through the Microsoft.Cdn Azure Resource Manager resource provider, a 115-operation REST contract on mana…
  api_count: 3
  score_band: exemplar
  score_composite: 80.0
  shared: 1
- slug: amazon-elasticache
  name: Amazon ElastiCache
  description: Amazon ElastiCache is a fully managed in-memory caching service supporting Redis and Memcached. ElastiCache makes it easy to deploy, operate, and scale popular open-source compatible in-memory data stores, improving the performance of web applications.
  api_count: 14
  score_band: exemplar
  score_composite: 75.0
  shared: 1
- slug: google-cloud-cdn
  name: Google Cloud CDN
  description: Google Cloud CDN (Content Delivery Network) uses Google's globally distributed edge points of presence to cache HTTP(S) load-balanced content close to users. It accelerates content delivery, reduces serving costs, and improves availability by leveraging Google's global network infrastructure for fa…
  api_count: 1
  score_band: exemplar
  score_composite: 71.2
  shared: 1
- slug: pagerender-io
  name: Pagerender
  description: Pagerender (pagerender.io) is a prerendering and indexing service for JavaScript-heavy websites, built first for large multi-brand iGaming platforms. It renders pages in real Chrome, caches the finished HTML and serves it to search engine and AI crawlers while visitors go straight to the origin, th…
  api_count: 1
  score_band: strong
  score_composite: 65.2
  shared: 1
- slug: warpbuild
  name: WarpBuild
  description: WarpBuild provides managed GitHub Actions runners that it positions as a drop-in replacement for GitHub-hosted runners, running Linux x86 and arm64, macOS and Windows jobs faster and at lower cost. Its CI platform also includes Docker builders, Docker layer caching, an Actions cache, snapshot and p…
  api_count: 1
  score_band: strong
  score_composite: 57.8
  shared: 1
- slug: danubedata-ro
  name: Danube Data
  description: DanubeData provides managed EU cloud infrastructure, offering virtual machines, managed databases, in‑memory caches, object storage and serverless containers to developers and businesses. The platform includes a CLI, Terraform and Pulumi providers, and a managed Kubernetes control plane, all hosted…
  api_count: 1
  score_band: developing
  score_composite: 52.7
  shared: 1
- slug: ezoic
  name: ezoic
  description: Ezoic is a website monetization and audience-growth platform for publishers, and a performance advertising marketplace for brands. Publishers integrate EzoicAds (via JavaScript, mobile SDKs for Android/iOS/Flutter/React Native/Unity, or framework SDKs for Angular/React/Vue) to run native, sticky, v…
  api_count: 2
  score_band: developing
  score_composite: 51.7
  shared: 1
- slug: momento
  name: Momento
  description: Momento is a serverless data platform that provides low-latency, pay-as-you-go infrastructure without servers to provision, tune, or scale. Its core services are Momento Cache (an ephemeral serverless cache and drop-in Redis replacement), Momento Topics (a serverless publish/subscribe event bus), a…
  api_count: 1
  score_band: developing
  score_composite: 47.8
  shared: 1
- slug: nginx
  name: NGINX
  description: NGINX is a high-performance open-source web server, reverse proxy, and API gateway widely used for load balancing, SSL termination, caching, and traffic management for APIs and microservices. Originally written by Igor Sysoev and released under the 2-clause BSD license, NGINX powers a significant p…
  api_count: 1
  score_band: developing
  score_composite: 47.3
  shared: 1
- slug: apache-ignite
  name: Apache Ignite
  description: Apache Ignite is a distributed database for mission-critical high-velocity applications requiring in-memory performance. It provides ACID transactions, SQL queries, key-value storage, compute grid, and backpressured streaming across distributed clusters. Governed by the Apache Software Foundation u…
  api_count: 1
  score_band: developing
  score_composite: 41.4
  shared: 1
- slug: turborepo
  name: Turborepo
  description: Turborepo is a high-performance build system for JavaScript and TypeScript codebases, built by Vercel and written in Rust. It accelerates monorepo development by orchestrating task pipelines with explicit dependency graphs, hashing task inputs to skip redundant work, and caching task outputs locall…
  api_count: 1
  score_band: thin
  score_composite: 38.4
  shared: 1
- slug: avrea
  name: Avrea
  description: 'Avrea is CI/CD infrastructure for GitHub Actions: high-performance managed runners (AMD EPYC and Apple M-series), smart multi-system caching, and full build observability with flaky-test detection and live SSH debugging into running jobs. A one-line change to a GitHub Actions workflow migrates jobs…'
  api_count: 0
  score_band: thin
  score_composite: 35.3
  shared: 1
- slug: apache-geode
  name: Apache Geode
  description: Apache Geode is an in-memory data management platform that provides real-time, consistent access to data-intensive applications throughout widely distributed cloud architectures. It pools memory, CPU, network resources, and local disk storage across multiple processes, offering a REST API for data…
  api_count: 1
  score_band: thin
  score_composite: 34.1
  shared: 1
- slug: gridgain
  name: GridGain
  description: GridGain is a unified real-time data platform that provides in-memory computing for transactions, analytics, and AI workloads. Built on top of Apache Ignite, it offers distributed database, caching, and computing capabilities for high-performance data-intensive applications.
  api_count: 1
  score_band: thin
  score_composite: 29.7
  shared: 1
- slug: blacksmith-sh
  name: Blacksmith
  description: Blacksmith runs your GitHub Actions up to 2x faster at half the cost on a fleet of modern gaming-CPU bare metal, booting ephemeral Firecracker microVMs in under three seconds. It is a drop-in replacement integrated as a GitHub App and selected via runs-on runner tags, with a co-located CI cache, 40…
  api_count: 1
  score_band: thin
  score_composite: 28.3
  shared: 1
- slug: openpipe
  name: OpenPipe
  description: OpenPipe is a fine-tuning and inference platform for distilling expensive frontier-LLM workloads into smaller, cheaper specialized models. Captures production traces (OpenAI and Anthropic), fine-tunes, evaluates with judges, caches results, and serves the result via OpenAI-compatible API. Also supp…
  api_count: 1
  score_band: thin
  score_composite: 28.2
  shared: 1
- slug: superapi
  name: SuperAPI
  description: SuperAPI (Super API, Inc.) is a Y Combinator-backed, plug-and-play API caching gateway with automatic cache invalidation. It sits in front of a customer's existing API as a managed reverse proxy on AWS or GCP, serves cached responses for read endpoints, and keeps the cache fresh by listening to the…
  api_count: 1
  score_band: emerging
  score_composite: 25.1
  shared: 1
- slug: tailcall
  name: Tailcall
  description: Tailcall is a high-performance GraphQL API gateway and runtime that lets developers compose multiple upstream REST, gRPC, and GraphQL APIs into a unified GraphQL schema. Built in Rust, it offers declarative configuration via .graphql files with directives for HTTP, caching, batching, and security c…
  api_count: 2
  score_band: emerging
  score_composite: 24.5
  shared: 1
- slug: timesten
  name: TimesTen
  description: TimesTen is an in-memory relational database company that spun out of Hewlett-Packard Labs in Palo Alto in 1996 as TimesTen Performance Software, taking venture backing that included Lightspeed Venture Partners, and was acquired by Oracle Corporation in 2005. The product lives on as Oracle TimesTen…
  api_count: 0
  score_band: emerging
  score_composite: 24.1
  shared: 1
- slug: readyset
  name: ReadySet
  description: Readyset is a realtime SQL caching engine for Postgres and MySQL. It sits between applications and the database as a wire-compatible proxy, automatically caching the results of costly SELECT queries and keeping them up to date from the database replication stream with no application code changes or…
  api_count: 0
  score_band: emerging
  score_composite: 19.9
  shared: 1
- slug: varnish
  name: Varnish Cache
  description: Varnish Cache is a high-performance HTTP accelerator and reverse proxy designed for content-heavy dynamic websites and APIs. It sits in front of web servers and caches HTTP responses to serve repeated requests without hitting the backend, dramatically reducing load and latency. Varnish is configure…
  api_count: 3
  score_band: emerging
  score_composite: 16.5
  shared: 1
- slug: picasso
  name: Picasso
  description: Picasso is an image downloading and caching library for Android, focused on simplicity and minimal disk space usage. It is an open-source project by Square. Picasso is a client-side library, not a hosted HTTP API.
  api_count: 0
  score_band: minimal
  score_composite: 5.0
  shared: 1
provider_slugs:
- cloudflare
- cloudfront
- microsoft-azure-cdn
- amazon-elasticache
- google-cloud-cdn
- pagerender-io
- warpbuild
- danubedata-ro
- ezoic
- momento
- nginx
- apache-ignite
- turborepo
- avrea
- apache-geode
- gridgain
- blacksmith-sh
- openpipe
- superapi
- tailcall
- timesten
- readyset
- varnish
- picasso
related:
- slug: containers
  name: Containers
  shared: 1
- slug: dns
  name: DNS
  shared: 1
- slug: database
  name: Database
  shared: 1
- slug: gateway
  name: Gateway
  shared: 1
- slug: observability
  name: Observability
  shared: 1
- slug: security
  name: Security
  shared: 1
overview: 'Caching is one of the API Evangelist areas on the [APIs.io](https://apis.io/) network — a focused corner of the API landscape. The full area lives at [caching.apievangelist.com](https://caching.apievangelist.com).


  24 providers on the network work in this area, including Cloudflare, CloudFront, Microsoft Azure Cdn, Amazon ElastiCache, Google Cloud CDN, Pagerender, and 18 more — each links out to that provider''s APIs, schemas, and governance artifacts.


  Related areas: Containers, DNS, Database, and Gateway. Browse every area at [areas.apis.io](https://apis.io/areas/).'
terms: []
---
