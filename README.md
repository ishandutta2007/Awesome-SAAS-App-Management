# Awesome-SAAS-App-Management

# Top SaaS App Management Ecosystem

**Curated List of SaaS/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on SaaS Management Platforms (SMP), Shadow IT Discovery, License & Spend Optimization, Automated Onboarding/Offboarding, Identity Governance & Self-Service App Catalogs*  
**Last updated: December 2026**

This repository tracks notable **SaaS/enterprise platforms** and **open-source projects** for **SaaS App Management**. These systems give IT, Security, and FinOps teams centralized visibility and control over their SaaS stack—discovering Shadow IT applications, optimizing unused software licenses and renewals, automating employee onboarding/offboarding (SCIM/APIs), and governing user access permissions.

**Examples** include Rippling App Management, Okta Lifecycle Management, BetterCloud, Torii, Zluri, Josys, Lumos, Productiv, Trelica (by 1Password), and JumpCloud (the category leaders).

**Open-source emphasis**: Dedicated commercial SaaS Management Platforms rely on proprietary vendor integrations, so this section is heavily expanded with every major active open-source project for IT asset & software license management, Identity Governance & Administration (IGA), SSO & SCIM Identity Providers, SaaS API security/configuration auditors, Shadow IT endpoint scanners, and automated onboarding/offboarding workflow engines — ideal for IT administrators, CIOs, FinOps/Procurement teams, and DevSecOps engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Rippling App Management](https://rippling.com)**  
  Workforce-driven IT and SaaS management suite automating app provisioning, role-based license assignments, permission groups, and instant offboarding directly from HRIS triggers.

- **[Okta Lifecycle Management](https://okta.com)**  
  Enterprise Identity Cloud automating joiner-mover-leaver (JML) provisioning via SCIM 2.0, OAuth app governance, dynamic group rules, and periodic access certifications.

- **[BetterCloud](https://bettercloud.com)**  
  Leading SaaS Operations (SaaSOps) platform providing granular no-code onboarding/offboarding workflows, file-sharing security policies, and license management across Google Workspace, Microsoft 365, and Slack.

- **[Torii](https://toriihq.com)**  
  Distributed SaaS management platform discovering sanctioned and unsanctioned apps via browser extensions, SSO, and ERP data with automated license reclamation and renewal workflows.

- **[Zluri](https://zluri.com)**  
  Comprehensive SaaS Management Platform (SMP) and Identity Governance suite automating Shadow IT discovery, spend optimization, renewal calendars, and zero-touch onboarding/offboarding.

- **[Josys](https://josys.com)**  
  Unified IT device and SaaS lifecycle management platform centralizing software license tracking, Shadow IT discovery, employee onboarding/offboarding, and hardware inventory.

- **[Lumos](https://lumos.com)**  
  Autonomous Identity and AppStore platform combining SaaS spend optimization, self-service employee app request catalogs, and automated user access reviews.

- **[Productiv](https://productiv.com)**  
  SaaS Intelligence platform uniting feature-level license utilization analytics, contract metadata, and AI insights to optimize enterprise software renewals and spend.

- **[Trelica (by 1Password)](https://trelica.com)**  
  SaaS management and access governance solution combining app discovery, license optimization, vendor risk reviews, and automated provisioning workflows.

- **[JumpCloud](https://jumpcloud.com)**  
  Open directory platform offering automated SCIM/LDAP/SAML user provisioning, attribute-based group sync, SSO, and cross-platform device management from one console.

## Open-Source GitHub Projects

- **[Snipe-IT (`grokability/snipe-it`)](https://github.com)**  
  Leading open-source IT Asset Management (ITAM) platform tracking software licenses, seat assignments, expiration/renewal dates, vendor contracts, and employee hardware in one place.

- **[GLPI (`glpi-project/glpi`)](https://github.com)**  
  Enterprise-grade open-source ITSM and IT Asset Management suite featuring software inventory, license compliance auditing, contract management, and self-service request catalogs.

- **[MidPoint (`Evolveum/midpoint`)](https://github.com)**  
  Enterprise open-source Identity Governance and Administration (IGA) platform automating HR-driven joiner/mover/leaver provisioning, role mining, and periodic access certifications.

- **[Apache Syncope (`apache/syncope`)](https://github.com)**  
  Mature Apache top-level open-source digital identity management and governance system orchestrating user lifecycles, SaaS connectors, and compliance audits.

- **[authentik (`goauthentik/authentik`)](https://github.com)**  
  Modern, flexible open-source Identity Provider offering an employee application launchpad portal, outbound SCIM 2.0 provisioning, SAML/OIDC/LDAP, and granular access policies.

- **[Keycloak (`keycloak/keycloak`)](https://github.com)**  
  CNCF incubating open-source Identity and Access Management server providing centralized SaaS SSO, active session monitoring, client app inventories, and admin audit logs.

- **[ZITADEL (`zitadel/zitadel`)](https://github.com)**  
  Cloud-native open-source identity infrastructure with immutable event-sourced audit trails, delegated org administration, and OIDC/SAML app governance.

- **[Steampipe (`turbot/steampipe`)](https://github.com)**  
  Open-source zero-ETL SQL query engine enabling IT and security teams to audit active SaaS user seats, inactive accounts, and permissions across 140+ plugins (Google Workspace, Microsoft 365, Slack, Okta, GitHub).

- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com)**  
  High-performance open-source ELT framework written in Go that syncs SaaS and cloud configurations into SQL warehouses for continuous license, user, and posture analytics.

- **[Prowler (`prowler-cloud/prowler`)](https://github.com)**  
  Flagship open-source security posture scanner featuring SaaS Security Posture Management (SSPM) checks for Microsoft 365, Google Workspace, and GitHub alongside cloud infrastructure.

- **[Cartography (`cartography-cncf/cartography`)](https://github.com)**  
  CNCF open-source asset and identity graph tool consolidating SaaS identities, OAuth apps, and permissions (Okta, Google Workspace, GitHub) into Neo4j to visualize access relationships.

- **[osquery (`osquery/osquery`) & Fleet (`fleetdm/fleet`)](https://github.com)**  
  SQL-powered endpoint instrumentation framework and fleet manager used to discover Shadow IT desktop apps, browser extensions, and local SaaS tokens across employee laptops.

- **[n8n (`n8n-io/n8n`)](https://github.com)**  
  Fair-code/open-source workflow automation platform (BetterCloud/Torii automation alternative) with 400+ SaaS nodes for automating onboarding, license reclamation, and renewal alerts.

- **[Activepieces (`activepieces/activepieces`)](https://github.com)**  
  Open-source, no-code workflow automation platform with 200+ TypeScript connectors ideal for automating employee app provisioning and deprovisioning tasks.

- **[Nango (`NangoHQ/nango`)](https://github.com)**  
  Open-source unified OAuth and API integration infrastructure supporting 250+ SaaS providers—simplifying custom user provisioning, directory sync, and license utilization checks.

- **[Appsmith (`appsmithorg/appsmith`) & Budibase (`Budibase/budibase`)](https://github.com)**  
  Open-source low-code internal tool builders used to assemble Lumos-style self-service employee AppStores, software request portals, and manager approval queues.

- **[CISO Assistant (`intuitem/ciso-assistant-community`)](https://github.com)**  
  Modern open-source GRC platform featuring third-party vendor risk management, SaaS compliance tracking (SOC 2, ISO 27001, GDPR), and periodic access review workflows.

- **[Grist (`gristlabs/grist-core`) & NocoDB (`nocodb/nocodb`)](https://github.com)**  
  Open-source relational databases and Python-powered spreadsheets ideal for building collaborative SaaS spend ledgers, contract renewal trackers, and department chargeback models.

- **[Vaultwarden (`dani-garcia/vaultwarden`)](https://github.com)**  
  Self-hosted open-source enterprise password vault supporting SCIM/LDAP group sync and shared team collections for governing SaaS apps that lack native SSO/SCIM.

- **[Apache Superset (`apache/superset`) & Metabase (`metabase/metabase`)](https://github.com)**  
  Open-source business intelligence platforms connecting to Steampipe, CloudQuery, or ERP databases to visualize SaaS spend trends, unused seats, and Shadow IT metrics.

### Additional Strong Open-Source Options

- **[iTop (`Combodo/iTop`)](https://github.com)** for an ITIL-compliant open-source CMDB and IT service management system tracking SaaS business services, dependencies, and vendor SLAs.
- **[Ralph (`allegro/ralph`)](https://github.com)** for an open-source asset management and DCIM/CMDB system supporting software license tracking and organizational cost-center mapping.
