# Enterprise Print Fleet Management Platform

**Software requirements specification · Version 2.0**  
Single tenant · Linux containers · Enterprise single sign-on · Open-source software

## 1. Product overview

The platform gives internal IT and print management teams a single view of network printers, copiers and multifunction devices across enterprise sites. It discovers devices, collects meters, tracks supplies, detects faults and reports utilization and costs.

The organization hosts the application and controls its data. All required software must be open source. The system must support disconnected operation using internal infrastructure, including an internal identity provider. No external SaaS, license server, subscription or internet connection is required.

**Reading guide.** “Shall” and “must” identify requirements. Proposed defaults, sizing estimates, example group names and technology recommendations are configurable or subject to validation.

## 2. Changes from the original specification

| Previous scope | Enterprise scope |
|---|---|
| Multiple dealers and customers | One organization with sites, departments and cost centers |
| Customer portal and local accounts | Internal web access through enterprise SSO |
| Windows collection agent | Containerized Linux collector |
| External billing | Internal cost allocation and chargeback reports |
| Dealer supply fulfillment | Stockrooms, transfers and procurement requests |
| Commercial ERP connectors and reporting | Open APIs, configurable adapters and open-source reporting libraries |
| Hosted services | Self-hosted infrastructure |
| White labeling, subscription and license management | Removed |
| Local USB monitoring | Optional future capability |
| Remote installation and automatic agent updates | Controlled container deployments and image upgrades |

## 3. System architecture

Use a modular backend with independently deployable processing and collection services.

```text
Enterprise browser <---- OIDC sign-in ----> Enterprise identity provider
        | HTTPS                                      |
        v                                            |
  Nginx reverse proxy ----> React web interface      |
        |                                            |
        +-----------------> FastAPI backend <--------+
        |                        |      |
        |                  PostgreSQL  Valkey <--- Scheduler
        |                        |      |
        |                     Background workers
        |
        +-----------------> Collection API (backend)
        ^
        | Outbound HTTPS from each collector, with mTLS support
        |
   +----+----------------+-----------------+
   |                     |                 |
Site A collector    Site B collector   Site C collector
   | SNMP / IPP          |                 |
Site A printers     Site B printers    Site C printers
```

**Centralized deployment.** A single collector monitors reachable network segments where routing, firewall policy and WAN reliability permit.

**Distributed deployment.** Place lightweight collectors in remote sites, isolated printer VLANs or restricted zones. Each initiates outbound HTTPS to the central service and retrieves assignments. No inbound management connection is required.

## 4. Open-source technology stack

| Component | Recommended technology | Indicative license or distribution |
|---|---|---|
| Operating system | Debian | Open-source distribution |
| Container runtime | Podman | Apache-2.0 |
| Deployment | Podman Compose / Quadlet | GPL-2.0 / Apache-2.0 |
| Optional orchestration | Kubernetes | Apache-2.0 |
| Reverse proxy | Nginx OSS | BSD-2-Clause |
| Backend | Python | PSF |
| API and validation | FastAPI, Pydantic | MIT |
| ORM and migrations | SQLAlchemy, Alembic | MIT |
| Database and historical partitioning | PostgreSQL | PostgreSQL License |
| Cache and broker | Valkey | BSD-3-Clause |
| Tasks and schedules | Celery, Celery Beat | BSD-3-Clause |
| Collection | PySNMP | BSD-2-Clause |
| Collector cache | SQLite | Public domain |
| Frontend | React, TypeScript, Vite | MIT / Apache-2.0 / MIT |
| Components and tables | Material UI Core, TanStack Table | MIT |
| Charts | Apache ECharts | Apache-2.0 |
| Identity provider | Keycloak | Apache-2.0 |
| OIDC client | Authlib | BSD-3-Clause |
| PDF and Excel | WeasyPrint, openpyxl | BSD-3-Clause / MIT |
| Monitoring | Prometheus, Grafana OSS | Apache-2.0 / AGPL-3.0 |
| Backup | pgBackRest | MIT |
| Testing | pytest, Playwright | MIT / Apache-2.0 |

Verify licenses against pinned releases, container contents and transitive dependencies. Generate a software bill of materials (SBOM) and dependency license inventory for every release. Exclude incompatible terms, proprietary editions, paid features and external activation. Support installation from an internal registry. Commercial sponsorship of an open-source project is acceptable when its selected edition meets these requirements.

## 5. Container architecture

| Container | Responsibility | Deployment |
|---|---|---|
| `print-proxy` | TLS and reverse proxy | Required |
| `print-web` | Browser application | Required |
| `print-api` | REST API and business logic | Required |
| `print-worker` | Background processing and analytics | Required |
| `print-scheduler` | Scheduled tasks | Required |
| `print-collector` | Discovery and polling | Required |
| `print-db` | PostgreSQL | Required |
| `print-valkey` | Queue and cache | Required |
| `print-keycloak` | Local SSO or identity federation | Optional with existing IdP |
| `print-prometheus` | Metrics | Optional |
| `print-grafana` | Infrastructure dashboards | Optional |
| `print-backup` | Scheduled database backups | Recommended |

The API, worker and scheduler may share an image with distinct startup commands.

| ID | Requirement |
|---|---|
| CON-001 | Run all application services in Linux containers. |
| CON-002 | Use OCI-compatible images. |
| CON-003 | Support Podman without Docker Desktop. |
| CON-004 | Support rootless container execution wherever practical. |
| CON-005 | Run containers as non-root users. |
| CON-006 | Persist data outside container writable layers. |
| CON-007 | Provide health checks for all services. |
| CON-008 | Restart failed services automatically. |
| CON-009 | Externalize configuration. |
| CON-010 | Use protected secret files or a compatible secret manager. |
| CON-011 | Support image version pinning. |
| CON-012 | Automate migrations through a controlled deployment process. |
| CON-013 | Support offline installation and upgrades. |
| CON-014 | Require no privileged application containers. |
| CON-015 | Support graceful shutdown. |

### Suggested project layout

```text
print-management/
├── compose.yaml, .env.example, README.md, LICENSE
├── backend/
│   ├── Containerfile
│   ├── app/ (api, auth, models, schemas, services, tasks, integrations, reporting)
│   ├── migrations/
│   └── tests/
├── frontend/ (Containerfile, src, tests)
├── collector/ (Containerfile, protocols, discovery, polling, profiles, storage, tests)
├── deployment/ (nginx, podman, kubernetes, prometheus, backup)
├── scripts/ (install.sh, upgrade.sh, backup.sh, restore.sh)
└── docs/ (architecture, installation, administration, device-profiles, api)
```

## 6. Authentication and single sign-on

All interactive users sign in through enterprise SSO. Require OpenID Connect (OIDC) for sign-in and OAuth 2.0 for API authorization. Support standards-compatible providers such as Keycloak and Authentik. Use Keycloak when the organization needs a fully open-source local identity provider.

Optional integrations include SAML 2.0 federation, LDAP/LDAPS or Kerberos through an identity provider, and SCIM 2.0 provisioning. An existing enterprise directory such as Active Directory or OpenLDAP may supply identities through federation. The application must remain deployable entirely with open-source components.

```text
Browser request → Valid session? → Yes → Authorized dashboard
                         ↓ No
               IdP sign-in and MFA
                         ↓
               OIDC authorization code
                         ↓
               Backend validates identity
                         ↓
               Map groups to roles → No matching role → Deny
                         ↓
               Secure session → Authorized dashboard
```

| ID | Requirement |
|---|---|
| AUTH-001 | Use OIDC Authorization Code Flow with PKCE. |
| AUTH-002 | Redirect unauthenticated users to the configured identity provider. |
| AUTH-003 | Validate signatures, issuer, audience, expiry, state and nonce as applicable. |
| AUTH-004 | Support automatic signing key rotation. |
| AUTH-005 | Provision users just in time. |
| AUTH-006 | Map identity provider groups to application roles. |
| AUTH-007 | Support centrally managed multifactor authentication. |
| AUTH-008 | Make session timeouts configurable. |
| AUTH-009 | Support application logout and provider logout where available. |
| AUTH-010 | Record successful and failed authentication events. |
| AUTH-011 | Deny users without an authorized role. |
| AUTH-012 | Store no enterprise user passwords. |
| AUTH-013 | Allow configurable group claim names. |
| AUTH-014 | Reassess authorization periodically following group changes. |
| AUTH-015 | Provide dedicated service identities for automation. |
| AUTH-016 | Disable local password login by default. |
| AUTH-017 | Protect identity provider configuration in deployment settings. |

Use backend-managed sessions. Suggested defaults are 30 minutes idle, 8 hours maximum lifetime and authorization reassessment every 15 minutes. Set session cookies to `Secure`, `HttpOnly` and `SameSite=Lax`.

## 7. Role-based access control (RBAC)

Map enterprise groups to functional roles and site scopes through administration settings. The backend shall enforce both on every operation, including exports, reports and background jobs.

| Example group | Role | Scope |
|---|---|---|
| PrintMgmt-SystemAdmins | System Administrator | Full configuration and audit access |
| PrintMgmt-Admins | Print Administrator | Fleet and collector management |
| PrintMgmt-Helpdesk | Help Desk | Diagnostics and fault management |
| PrintMgmt-Supplies | Supply Manager | Consumables and replenishment |
| PrintMgmt-Finance | Finance Analyst | Usage and cost allocation |
| PrintMgmt-London / PrintMgmt-Sydney | Site Manager | Assigned locations only |
| PrintMgmt-Auditors | Auditor | Read-only records and audit history |
| PrintMgmt-Viewers | Viewer | Read-only fleet access |
| Dedicated service identity | API Service Account | Explicit machine permissions |

### Default permission matrix

| Function | System admin | Print admin | Help desk | Supply | Finance | Viewer |
|---|---|---|---|---|---|---|
| View fleet, meters and reports | Yes | Yes | Yes | Yes | Yes | Yes |
| Edit devices | Yes | Yes | Limited | — | — | — |
| Manage collectors, ranges and integrations | Yes | Yes | — | — | — | — |
| Manage alerts | Yes | Yes | Yes | Limited | — | — |
| Manage supplies | Yes | Yes | — | Yes | — | — |
| Manage rates | Yes | — | — | — | Yes | — |
| Configure SSO and system settings | Yes | — | — | — | — | — |
| View administrative audit logs | Yes | — | — | — | — | — |

## 8. Enterprise organizational structure

Track physical location and administrative ownership independently.

```text
Enterprise → Region → Site → Building → Floor → Room → Printer
Enterprise → Business unit → Department → Cost center → Assigned devices
```

| ID | Requirement |
|---|---|
| ORG-001 | Maintain a single enterprise organization. |
| ORG-002 | Support multiple regions and sites. |
| ORG-003 | Support buildings, floors and rooms. |
| ORG-004 | Support departments and cost centers. |
| ORG-005 | Assign devices to physical locations. |
| ORG-006 | Assign devices to business units and cost centers. |
| ORG-007 | Associate network ranges with locations. |
| ORG-008 | Automatically assign locations from network ranges. |
| ORG-009 | Allow manual location overrides. |
| ORG-010 | Preserve location and ownership history. |
| ORG-011 | Support bulk CSV import and export. |
| ORG-012 | Maintain site-specific support and supply contacts. |

For example, printer `PRN-LON-031` (asset `IT-004521`) on `10.20.30.0/24` belongs to Finance, cost center `FIN-1020`, in Europe, London Headquarters, Building A, floor 3, room 3.14.

## 9. Linux collection service

The headless collector requires no installation on network printers or end-user workstations.

| ID | Requirement |
|---|---|
| COL-001 | Run as a Linux container. |
| COL-002 | Support x86-64. |
| COL-003 | Support ARM64 where practical. |
| COL-004 | Enroll securely with the central platform. |
| COL-005 | Authenticate using individual collector credentials or certificates. |
| COL-006 | Retrieve configuration from the central platform. |
| COL-007 | Monitor configured network segments. |
| COL-008 | Support scheduled and manually requested collection. |
| COL-009 | Maintain a persistent SQLite queue during outages. |
| COL-010 | Upload queued readings automatically after recovery. |
| COL-011 | Provide configurable concurrency and timeouts. |
| COL-012 | Report version and health. |
| COL-013 | Operate without internet access. |
| COL-014 | Support controlled container image upgrades. |
| COL-015 | Require no direct central database access. |
| COL-016 | Support multiple enterprise collectors. |
| COL-017 | Prevent duplicate polling from overlapping assignments. |
| COL-018 | Retrieve updated device profiles centrally. |

### Monitoring protocols

| Protocol | Port | Policy |
|---|---|---|
| SNMPv3 | UDP 161 | Preferred with authentication and privacy |
| SNMPv2c | UDP 161 | Required legacy support |
| SNMPv1 | UDP 161 | Optional, disabled by default |
| IPP / IPPS | TCP 631 | Recommended for capabilities and status, prefer encryption |
| HTTPS | TCP 443 | Optional device information |
| HTTP | TCP 80 | Disabled by default |
| ICMP | — | Optional availability test |
| SNMP traps | UDP 162 | Future event notifications |

Configure credentials by collector, site, network range and device. Make every polling interval configurable through the web interface.

| Activity | Default interval |
|---|---|
| Collector heartbeat | 5 minutes |
| Device status, faults and configuration synchronization | 15 minutes |
| Supply levels | 4 hours |
| Meter readings and discovery | 24 hours |
| Device metadata | 7 days |

## 10. Core printer management functionality

### 10.1 Device discovery (DIS)

Discover printers within authorized IPv4 ranges and CIDR subnets, plus explicitly configured IPv6 addresses. Honor exclusions. Identify manufacturer, model, serial number and unique identifiers. Match devices across IP changes, prevent duplicate records, flag new or missing devices and assign locations from network configuration. Allow manual registration and monitoring exclusions.

### 10.2 Device inventory (DEV)

| Category | Attributes |
|---|---|
| Identity and network | Manufacturer, model, serial, asset tag, IP, MAC, hostname, DNS name |
| Location and ownership | Region, site, building, floor, room, department, cost center, responsible team |
| Hardware | Firmware, type, installed options |
| Capabilities | Color, duplex, print, copy, scan, fax |
| Lifecycle | Purchase, installation and warranty dates |
| Monitoring | Collector, last contact, profile, status, supply condition, faults |
| Financial | Purchase and lease costs, cost-per-page rates |

Support tags, custom fields, bulk editing, asset integration, replacement relationships, maintenance notes, authorized printer administration links, reassignment history, retirement and archival.

### 10.3 Meter readings (MTR)

Store historical total, monochrome, color, copy, print, scan, fax, duplex, large-format and manufacturer-specific counters where available. Distinguish sheets from impressions. Calculate usage over selectable periods, flag stale or missing readings and detect anomalies and resets. Preserve originals when recording audited manual corrections. Generate monthly departmental usage reports and scheduled CSV and Excel exports.

### 10.4 Consumable monitoring (SUP)

Monitor toner, ink, drums, fusers, transfer belts, waste toner containers, maintenance kits and other replaceable components. Show raw readings, remaining percentage where known, consumption history, estimated days remaining, replacement date, compatible part numbers, last replacement, available stock and outstanding requests.

### 10.5 Predictive supply management (PRD)

```text
Average daily consumption = Consumption during period / Elapsed days
Estimated days remaining  = Remaining level / Average daily consumption
Replenishment date        = Estimated exhaustion date − Lead time − Safety margin
```

Use consistent units and valid readings from the same replacement cycle. Account for utilization, non-working days, lead times, stock and pending requests. Show forecast confidence. With insufficient data or no positive consumption rate, suppress the estimate and use configured thresholds where available.

### 10.6 Fault monitoring (FLT)

Track jams, paper shortages, open covers, empty supplies, service requirements, hardware faults, communication failures, unsupported responses and exhausted maintenance components. Record detection and resolution times, duration, severity and recurrence count.

## 11. Internal consumable inventory management

Track toner, drums, maintenance kits and other supplies across central warehouses, regional warehouses and site stockrooms.

| ID | Requirement |
|---|---|
| INV-001 | Maintain a consumable product catalog. |
| INV-002 | Map products to compatible models. |
| INV-003 | Track quantities by storage location. |
| INV-004 | Support minimum and maximum stock levels. |
| INV-005 | Record receipts. |
| INV-006 | Record issues. |
| INV-007 | Transfer stock between locations. |
| INV-008 | Reserve stock for pending replacements. |
| INV-009 | Generate low-stock alerts. |
| INV-010 | Maintain supplier information. |
| INV-011 | Track purchase prices. |
| INV-012 | Recommend procurement quantities. |
| INV-013 | Preserve complete transaction history. |
| INV-014 | Support stocktaking and adjustments. |
| INV-015 | Associate issued supplies with printers. |

```text
Low toner → Forecast depletion → Check outstanding requests
                                      ↓ New request
                               Check local stock
                              /                 \
                       Available             Unavailable
                           ↓                      ↓
                       Reserve           Check central stock
                                         /                 \
                                     Transfer       Procurement request
                                         \                 /
                                          Receive and reserve
                           ↓                      ↓
                        Issue → Confirm installation → Close request
```

Keep automatic ordering from external suppliers disabled unless explicitly configured.

## 12. Enterprise alert management (ALT)

| Alert | Default trigger | Severity |
|---|---|---|
| Low toner | Below 15% | Warning |
| Critical toner | Below 5% | High |
| Empty toner | Device reports empty | Critical |
| Predicted depletion | Within 7 days | Warning |
| Offline device | Unreachable for 2 hours | Warning |
| Extended outage | Unreachable for 24 hours | High |
| Offline collector | No heartbeat for 15 minutes | Critical |
| Service required | Device reports service fault | High |
| Meter anomaly | Unexpected decrease | Warning |
| Missing meter | No successful reading for 48 hours | Warning |
| New device | Previously unknown printer | Information |
| Low inventory | Below configured minimum | Warning |
| Warranty expiry | Within 60 days | Information |
| Excessive utilization | Above monthly threshold | Warning |

Allow global, site, model and device thresholds. Route notifications through internal SMTP, in-app messages, HTTPS webhooks, open-source ticketing, syslog or optional SNMP trap forwarding.

Support acknowledgement, assignment, escalation, automatic resolution, maintenance windows, scheduled suppression, deduplication, grouping, site routing, distribution lists, ticket references and historical reporting. Suppress dependent device connectivity alerts while a collector is unavailable.

## 13. Internal cost allocation (CST)

Report costs by enterprise, region, site, department, cost center and device. Include monochrome and color impression rates, consumables, service contracts, leases, depreciation, maintenance and optional paper costs. Avoid counting items already included in per-page agreements.

Support effective-dated rates per model or device, percentage splits for shared devices, monthly totals, budget comparisons, annual projections and finance exports.

### Example departmental report

At $0.008 per monochrome impression and $0.065 per color impression, the monthly cost equals both usage charges plus fixed costs.

| Department | Mono | Color | Fixed costs | Total cost |
|---|---:|---:|---:|---:|
| Finance | 12,500 | 3,200 | $100 | $408.00 |
| Human Resources | 8,000 | 1,500 | $75 | $236.50 |
| Engineering | 22,000 | 8,000 | $150 | $846.00 |
| **Total** | **42,500** | **12,700** | **$325** | **$1,490.50** |

Device meters support device-level allocation. Per-user or per-job chargeback requires separate print accounting, such as an enterprise CUPS integration.

## 14. Enterprise dashboard (DSH)

The dashboard provides an enterprise-wide overview constrained by each user's permissions. Illustrative layout and figures follow.

```text
Print Fleet Management                                   User | Settings
Region       Site       Department       Manufacturer       Date
------------------------------------------------------------------------
Total devices    Online       Supply alerts     Critical faults
1,248            1,215        42                8
Monthly pages    Color ratio  Monthly cost      Stock shortages
1.42M            18.4%        $24,810           12
------------------------------------------------------------------------
Monthly volume trend              | Fleet health distribution
Departmental cost comparison      | Device count by manufacturer
------------------------------------------------------------------------
Critical alerts        Device | Site | Condition | Duration | Action
Upcoming replacements  Device | Supply | Remaining | Days left | Stock
```

Provide global search, persistent filters, configurable dates, drill-down, automatic refresh, light and dark themes, responsive layouts, CSV and Excel export, role-specific views and saved preferences.

## 15. Reporting and analytics (RPT)

| Report family | Standard reports |
|---|---|
| Inventory | Enterprise, site and departmental inventories |
| Meters and utilization | Current and historical readings, monthly usage, color versus monochrome |
| Finance | Departmental cost allocation |
| Supplies | Current levels, forecasts, stock by location, replacement history |
| Operations | Availability, communication failures and recurring faults |
| Lifecycle | Age, warranty expiration, underuse, overuse and consolidation opportunities |
| Data quality | Collector health, freshness, missing readings and anomalies |
| Audit | Administrative actions and configuration changes |

Generate PDF, XLSX and CSV using open-source libraries. Support scheduling, internal SMTP delivery, configurable columns, saved definitions, period comparisons, grouping, aggregation, site restrictions, custom titles, branding and historical snapshots.

## 16. Enterprise integrations (INT)

Only the configured identity provider is mandatory for interactive access. Keep other integrations optional.

| Interface or system | Purpose |
|---|---|
| OIDC, Keycloak, LDAP through IdP | Authentication and directory federation |
| SMTP | Alerts and reports |
| REST, webhooks, CSV, SFTP | Application access, events and scheduled exchanges |
| Prometheus, syslog, Zabbix | Metrics, centralized logging and monitoring |
| CUPS | Print queues and optional usage accounting |
| GLPI, Zammad, Snipe-IT | Assets, service management and ticketing |
| NetBox | Networks and sites |

### REST API

```http
GET    /api/v1/sites
GET    /api/v1/departments
GET    /api/v1/cost-centers
GET    /api/v1/devices
GET    /api/v1/devices/{id}
PATCH  /api/v1/devices/{id}
GET    /api/v1/devices/{id}/meters
GET    /api/v1/devices/{id}/supplies
GET    /api/v1/devices/{id}/faults
GET    /api/v1/devices/{id}/history
GET    /api/v1/collectors
POST   /api/v1/collectors/enroll
POST   /api/v1/collectors/{id}/heartbeat
GET    /api/v1/collectors/{id}/configuration
POST   /api/v1/collections
GET    /api/v1/alerts
POST   /api/v1/alerts/{id}/acknowledge
GET    /api/v1/inventory
POST   /api/v1/inventory/transactions
GET    /api/v1/costs
GET    /api/v1/reports
POST   /api/v1/reports/generate
GET    /api/v1/audit
GET    /api/v1/health
```

Provide OpenAPI documentation, versioning, pagination, filtering, sorting, role checks, OAuth 2.0 service authentication, rate limiting, idempotent collection ingestion, structured errors and request correlation IDs.

## 17. Database design

PostgreSQL is the authoritative database. The single organization needs no dealer or customer tenancy tables or tenant-specific partitioning.

### Core entities

| Domain | Tables |
|---|---|
| Enterprise | `organization_settings`, `regions`, `sites`, `buildings`, `floors`, `rooms`, `departments`, `cost_centers` |
| Identity | `users`, `roles`, `permissions`, `role_permissions`, `sso_group_mappings`, `user_site_access` |
| Collection | `collectors`, `network_ranges`, `credential_profiles`, `device_collections` |
| Fleet | `device_manufacturers`, `device_models`, `device_profiles`, `devices`, `device_assignments` |
| History | `meter_readings`, `consumables`, `consumable_readings`, `replacement_events`, `device_events` |
| Alerts | `alert_rules`, `alerts`, `notifications` |
| Inventory | `supply_products`, `stock_locations`, `stock_transactions`, `supply_requests` |
| Finance | `cost_rates`, `cost_allocations` |
| Administration | `report_definitions`, `report_schedules`, `integrations`, `audit_logs` |

### Entity relationships

```text
Organization
├── Regions → Sites → Buildings → Floors → Rooms
│                 ├── Collectors → Network ranges
│                 └── Stock locations
├── Departments → Cost centers
├── Devices
│   ├── Assignments, collections and meter readings
│   ├── Consumables → Readings and replacement events
│   └── Events, alerts, supply requests and cost allocations
├── Supply products → Stock transactions
├── Users → Roles and site access
└── Audit logs
```

### Configurable retention defaults

| Data | Retention |
|---|---|
| Device inventory | Until explicitly archived or deleted |
| Daily meters, audit history and cost allocations | 7 years |
| Consumable and alert history | 3 years |
| Device status transitions | 2 years |
| Collection diagnostics and generated reports | 30 days |
| Application logs | 90 days |

Separate current state from historical records. Use native PostgreSQL partitioning for large histories where appropriate. Consolidate unchanged status observations while preserving successful collection timestamps.

## 18. Printer compatibility architecture (CMP)

Use Printer-MIB v2 (RFC 3805), Host Resources MIB (RFC 2790), SNMPv3 (RFC 3411 series), IPP (RFC 8011) and standard system identification objects.

```text
profiles/
├── generic/
│   ├── printer-mib.yaml
│   └── host-resources.yaml
├── hp/
├── canon/
├── xerox/
├── ricoh/
├── konica-minolta/
├── kyocera/
├── sharp/
├── brother/
├── lexmark/
├── toshiba/
└── epson/
```

Use versioned, schema-validated declarative profiles for manufacturer and model detection, matching, protocols, meters, consumables, status normalization, fault translation, units, validation and firmware exceptions. Prohibit arbitrary code in uploaded profiles. Review redistribution rights for manufacturer MIBs and documentation before inclusion.

## 19. Security requirements

| ID | Requirement |
|---|---|
| SEC-001 | Require HTTPS for all web application access. |
| SEC-002 | Support enterprise-managed TLS certificates. |
| SEC-003 | Enforce enterprise SSO. |
| SEC-004 | Enforce backend role-based authorization. |
| SEC-005 | Encrypt stored monitoring credentials. |
| SEC-006 | Keep encryption keys separate from the database. |
| SEC-007 | Protect session-authenticated requests against CSRF. |
| SEC-008 | Validate all API inputs. |
| SEC-009 | Maintain administrative audit logs. |
| SEC-010 | Exclude sensitive information from logs. |
| SEC-011 | Support certificate and credential rotation. |
| SEC-012 | Restrict monitoring to approved network segments. |
| SEC-013 | Support centralized security logging. |
| SEC-014 | Scan dependencies and container images for vulnerabilities during builds. |
| SEC-015 | Generate SBOMs for released images. |

### Network controls

Restrict database access to authorized application services. Keep Valkey internal. Collectors have no database access and communicate with the API over HTTPS with mutual TLS support. Use read-only device credentials and prohibit SNMP writes. Restrict administrative interfaces to authorized enterprise networks. Only the reverse proxy should normally publish a user-facing port. Services shall operate without general internet access.

| Source | Destination | Port | Policy |
|---|---|---|---|
| Browser | Reverse proxy | TCP 443 | Required |
| Browser and backend | Identity provider | TCP 443 | Required |
| Collector | API via proxy | TCP 443 | Required |
| Collector | Printer | UDP 161 | Required for SNMP |
| Collector | Printer | TCP 631 / 443 | Optional IPP, IPPS or HTTPS |
| Backend and worker | PostgreSQL | TCP 5432 | Internal |
| Backend and worker | Valkey | TCP 6379 | Internal |
| Worker | SMTP | TCP 25, 465 or 587 | Configurable |
| Prometheus | Application metrics | Configurable | Optional |
| Services | Enterprise DNS | UDP/TCP 53 | As needed |

### Privacy

Exclude printed, scanned and stored documents, document titles and contents, individual job contents, address books and user passwords. Limit SSO identity storage to access control and audit needs.

## 20. Infrastructure and sizing

Preliminary estimates require load testing. Central server estimates exclude backup storage and separately hosted identity services.

| Central fleet size | vCPU | RAM | Initial SSD |
|---|---:|---:|---:|
| Up to 250 | 4 | 8 GB | 100 GB |
| 251–1,000 | 4–8 | 16 GB | 200 GB |
| 1,001–5,000 | 8–16 | 32 GB | 500 GB |
| 5,001–10,000 | 16 | 64 GB | 1 TB |
| Over 10,000 | Size application and database separately | Load test | Usage-dependent |

| Devices per collector | vCPU | RAM | Storage |
|---|---:|---:|---:|
| Up to 250 | 1 | 512 MB | 2 GB |
| 251–1,000 | 2 | 1 GB | 5 GB |
| 1,001–5,000 | 4 | 2–4 GB | 10 GB |

Target Debian stable, Ubuntu Server LTS, Rocky Linux and AlmaLinux. Use Debian with Podman and systemd Quadlet for the reference deployment. Provide Compose files for development, evaluation and smaller deployments.

## 21. Backup and disaster recovery (BCP)

| Control | Suggested target |
|---|---|
| Full database backup | Weekly |
| Differential backup | Daily |
| Write-ahead log archiving | Continuous |
| Recovery point objective | 15 minutes |
| Recovery time objective | 4 hours |
| Retention | 30 days |
| Restore tests | Quarterly |
| Encryption and off-host copies | Required |

Document open-source backup and restoration procedures for PostgreSQL, configuration, profiles, report definitions, custom templates, protected credential recovery material, version information and any locally hosted identity provider. Back up encryption keys separately under restricted access. Support restoration onto a replacement Linux server.

## 22. Application navigation

| Area | Screens |
|---|---|
| Dashboard | Fleet overview |
| Fleet | All, online, offline, newly discovered, groups, unmanaged, retired |
| Organization | Regions, sites, buildings, departments, cost centers |
| Meters | Current readings, history, usage analysis, exceptions |
| Supplies | Levels, forecasts, replacements, catalog, stock locations, transactions, requests |
| Alerts | Active, assigned to me, history, rules, maintenance windows |
| Costs | Overview, departmental costs, rates, budgets |
| Collectors | Status, network ranges, credential profiles, schedules, history |
| Reports | Standard, saved, scheduled, export history |
| Administration | System settings, SSO, role mappings, access, device profiles, integrations, audit logs, retention, health |

## 23. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-001 | Run all application services on Linux. |
| NFR-002 | Use only open-source software for required components. |
| NFR-003 | Support containerized installation. |
| NFR-004 | Operate without internet access. |
| NFR-005 | Target 10,000 monitored devices initially. |
| NFR-006 | Return dashboard responses within 3 seconds at the 95th percentile under agreed test load. |
| NFR-007 | Target 99.9% availability with appropriate redundancy. |
| NFR-008 | Cache at least 7 days of readings per collector at configured capacity. |
| NFR-009 | Provide enterprise SSO and role-based access. |
| NFR-010 | Update device profiles independently. |
| NFR-011 | Use portable OCI-compatible images. |
| NFR-012 | Provide structured logs and Prometheus-compatible metrics. |
| NFR-013 | Target WCAG 2.2 AA. |
| NFR-014 | Store UTC timestamps and localize their display. |
| NFR-015 | Support current Firefox, Chromium, Chrome and Edge. |
| NFR-016 | Version migrations and document rollback procedures. |
| NFR-017 | Support CSV, JSON, XLSX and database-level exports. |
| NFR-018 | Require no external telemetry, licensing servers or hosted services. |

## 24. Development roadmap

| Phase | Priority | Scope and deliverable |
|---|---|---|
| 1. Platform foundation | P0 | Deploy Linux containers, PostgreSQL schema and migrations, REST API, React interface, OIDC, role mapping, organizational structure, settings and audit logging. Deliver an authenticated application. |
| 2. Discovery and collection | P0 | Enroll collectors, manage ranges, implement SNMPv2c/v3 and Printer-MIB, discover devices, collect inventory, meters, supplies and status, cache offline readings and expose diagnostics. Deliver multi-segment monitoring. |
| 3. Operations | P0 | Deliver the MVP with dashboard, device details, history charts, supply views, alerts, SMTP, collector health, polling schedules, CSV and Excel exports, backup and recovery. |
| 4. Compatibility | P1 | Add manufacturer profiles, meter normalization, fault translations, replacement detection, supply mappings, automated tests and a compatibility matrix. |
| 5. Enterprise automation | P1 | Add forecasts, inventory, replenishment, cost allocation, scheduled reports, asset and help desk integrations, maintenance windows and routing. |
| 6. Advanced analytics | P2 | Add fleet optimization, predictive maintenance, replacement recommendations, environmental estimates, financial forecasting, CUPS, custom reports, high availability templates and Kubernetes support. |

## 25. Acceptance criteria

| ID | Test | Expected result |
|---|---|---|
| AC-001 | Deploy on clean Debian with Podman. | All required services start. |
| AC-002 | Block internet access. | Core functionality continues using internal infrastructure. |
| AC-003 | Sign in through SSO. | The user receives the mapped role. |
| AC-004 | Authenticate without an authorized group. | Access is denied. |
| AC-005 | Remove an authorized SSO group. | Access is revoked within the reassessment period. |
| AC-006 | Sign in with site restrictions. | Only authorized sites and devices are accessible. |
| AC-007 | Deploy a remote collector. | It registers through outbound HTTPS. |
| AC-008 | Discover 20 reachable supported printers. | All 20 are identified. |
| AC-009 | Repeat discovery. | No duplicate devices appear. |
| AC-010 | Change a printer's IP address. | Existing history is retained. |
| AC-011 | Collect meter readings. | Values match corresponding printer configuration reports. |
| AC-012 | Lower toner below a threshold. | One appropriate alert is created. |
| AC-013 | Disconnect the collector from the server. | Readings continue to accumulate locally. |
| AC-014 | Restore connectivity. | Queued readings upload without duplication. |
| AC-015 | Stop a collector. | A collector alert appears without mass printer outage alerts. |
| AC-016 | Generate departmental cost reports. | Usage and configured costs reconcile. |
| AC-017 | Restart all containers. | Data and configuration persist. |
| AC-018 | Restore a backup on a replacement server. | Application data is recovered. |
| AC-019 | Upgrade an application image. | Migrations complete and data is preserved. |
| AC-020 | Review the dependency inventory. | All required components meet the open-source policy without paid licensing. |
| AC-021 | Attempt an unauthorized API operation. | The request is denied and logged. |
| AC-022 | Rotate collector credentials. | Old credentials cannot authorize new connections. |
| AC-023 | Inspect collected printer data. | No document contents or individual print job information appear. |

## 26. Recommended initial implementation

Start on a single Debian VM with Podman, systemd Quadlet and Nginx OSS. Use React, TypeScript, Material UI Core and Apache ECharts for the interface. Run FastAPI with PostgreSQL, Celery and Valkey. Use PySNMP and SQLite in collectors, with remote collectors where network boundaries require them.

Connect OIDC to the enterprise provider or self-host Keycloak. Generate reports with WeasyPrint and openpyxl, back up with pgBackRest and monitor with Prometheus and Grafana OSS.

Test representative printer models and firmware early. Compare normalized counters against device configuration reports before using readings for cost allocation. Validate sizing, recovery targets and the licensing of pinned dependencies before production rollout.
