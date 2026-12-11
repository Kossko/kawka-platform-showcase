# ADR-004 — Run consignment and PDF rendering on ARM64

## Context

SOR needs a deployable service for association sales and settlement operations. Its PDF export renders documents with a Chromium browser. The available edge device is an ARM64 NVIDIA Jetson.

## Decision

Deploy the NestJS application with Docker Compose on Jetson. Install and run native Chromium in the service container for PDF export. Use a SQL Server-compatible database outside the edge device and connect through a private network.

## Alternatives considered

The repository includes a local Compose variant with SQL Server and a separate Jetson variant using external SQL. The edge deployment uses the latter to accommodate ARM64. The browser build packaged for the target operating system replaces the browser download used in other environments.

## Consequences

The application and PDF renderer can deploy together. The device depends on connectivity to the external database. ARM64 images, Chromium and fonts need verification on the target architecture. The documented layout places the service close to the association's operators while retaining an external data store.

[SOR module](../modules/sor.md)
