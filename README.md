# SAML Single Sign On with Microsoft Entra ID

> **Loom walkthrough (5 min):** _link coming soon_

**Lab 5 of the Lakeview Health identity series.**

**The problem:** every app with its own username and password means another password to reuse, forget or phish, and another account to remember to remove when someone leaves. Lakeview Health wants staff to sign in to apps with their one Entra account, behind the MFA policy from [Lab 4](https://github.com/jasonroland-tech/entra-conditional-access-lab).

**What I built:** SAML 2.0 single sign on to the Microsoft Entra SAML Toolkit, a free gallery app built for practicing SAML. Entra is the identity provider, the app trusts Entra's signing certificate, and access is assigned to a dynamic group, so joiners get the app and leavers lose it automatically.

**Outcome:** users start at the app, are sent to Microsoft to sign in with MFA, and come back signed in with no app password.

| | |
| --- | --- |
| **Tools** | Microsoft Entra ID enterprise apps, SAML 2.0, Microsoft Entra SAML Toolkit, Conditional Access, dynamic groups |
| **Skills** | Federation, IdP and SP configuration, certificate trust, claims, group based app assignment, SAML troubleshooting |
| **Time** | About 45 minutes |

---

## Architecture

```mermaid
sequenceDiagram
    actor U as User
    participant SP as SAML Toolkit<br/>(Service Provider)
    participant IdP as Microsoft Entra ID<br/>(Identity Provider)
    U->>SP: Open the app's sign in page
    SP->>IdP: SAML request: "who is this?"
    IdP->>U: Sign in + Conditional Access (MFA)
    IdP->>SP: Signed SAML response posted to the Reply URL (ACS)
    SP->>SP: Verify signature with Entra's certificate
    SP->>U: Signed in, no app password
```

**Configuration**

| Setting | Value | Where it came from |
| --- | --- | --- |
| Identifier (Entity ID) | `https://samltoolkit.azurewebsites.net` | Set by the gallery app |
| Reply URL (ACS) | `https://samltoolkit.azurewebsites.net/SAML/Consume/<id>` | The toolkit, after creating its SSO configuration |
| Sign on URL | `https://samltoolkit.azurewebsites.net/SAML/Login/<id>` | The toolkit, after creating its SSO configuration |
| Claims | givenname, surname, emailaddress, name, NameID = UPN | Entra defaults |
| Signing certificate | Certificate (Raw), valid 3 years | Downloaded from Entra, uploaded to the toolkit |

---

## Prerequisites

| Need | Details |
| --- | --- |
| Role | Application Administrator or Cloud Application Administrator |
| License | Entra ID P1 or P2 to assign the app to a group (a trial works) |
| Group | `DYN-Clinical-Staff` from [Lab 3](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) |
| App account | A free account on the Microsoft Entra SAML Toolkit site |
| Software | None. Optional: a browser SAML tracer extension for troubleshooting |

## Naming conventions

| Item | Pattern | Example |
| --- | --- | --- |
| Enterprise app | The gallery name, unchanged | `Microsoft Entra SAML Toolkit` |
| Access group | Assign apps to groups, never to individuals | `DYN-Clinical-Staff` |
| Sign in name (NameID) | The user's UPN | `user@<tenant>.onmicrosoft.com` |

---

## How it works

### 1. Add the app from the gallery

<img src="screenshots/01-saml-toolkit-added.png" width="850" alt="Microsoft Entra SAML Toolkit added as an enterprise app">

### 2. Assign access to a group, not people
Assigned to Jason Roland and the `DYN-Clinical-Staff` dynamic group from [Lab 3](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab). New Clinical hires get the app automatically, and leavers lose it.

<img src="screenshots/02-users-and-groups-assigned.png" width="850" alt="Users and groups assigned to the app">

### 3. Configure Entra's side of the trust
Entered the identifier and URLs from the vendor's guide, kept the default claims, and downloaded Entra's token signing certificate.

<img src="screenshots/03-saml-config-step49.png" width="850" alt="Basic SAML configuration in Entra">

### 4. Configure the app's side of the trust
Registered a matching user in the toolkit, then created its SSO configuration with Entra's login URL, identifier, logout URL and the certificate. The toolkit returned its own unique Reply (ACS) and sign on URLs, which I pasted back into Entra so they match exactly.

<img src="screenshots/04-toolkit-sp-config-created.png" width="850" alt="SAML Toolkit SSO configuration created">

### 5. Test service provider initiated sign in
Started at the app's login page, was sent to Microsoft to sign in, and came back signed in without the toolkit password.

<img src="screenshots/05-sp-initiated-login-page.png" width="850" alt="App login page redirecting to Microsoft">

<img src="screenshots/06-signed-in-via-sso.png" width="850" alt="Signed in to the toolkit via SSO">

---

## Results

| Test | Expected | Result |
| --- | --- | --- |
| Federation | Entra issues signed SAML responses to the app | ✅ |
| Certificate trust | App verifies Entra's signature | ✅ |
| Group assignment | Dynamic group grants access; no individual assignments for staff | ✅ |
| SP initiated SSO | App → Microsoft sign in with MFA → back signed in | ✅ |
| No app password | User never types the toolkit password | ✅ |

---

## Verification checklist

- [x] App added from the gallery
- [x] Access assigned to a group
- [x] Entity ID, Reply URL and Sign on URL match on both sides
- [x] Entra's signing certificate uploaded to the toolkit
- [x] Sign in from the app sends the user to Microsoft and back, signed in
- [x] No app password used

---

## Troubleshooting and lessons learned

- **The SAML URLs always come from the app's side:** the vendor's guide, the app's SSO settings page, or its metadata file. Entra and Okta never invent them.
- **The Reply URL must match exactly.** The toolkit listens at a URL unique to each configuration. A mismatch gives `AADSTS50011` (reply URL does not match), the most common SAML ticket.
- **SAML trust has two halves.** Entra trusts the app's URLs; the app trusts Entra's certificate. Both sides must be configured, and the certificate's expiry date is worth tracking.
- **The app still needs to know the user.** The toolkit matches the incoming NameID (email) to a registered user, the same way real apps need a matching account or just in time provisioning.

---

## Cleanup

1. Entra admin center > **Enterprise apps** > Microsoft Entra SAML Toolkit > **Properties** > **Delete**.
2. In the toolkit, delete the SSO configuration and your account.
3. If you keep it, put the certificate's expiry date (3 years) on a calendar.

## What I'd do in production

- **Track certificate expiry** and set the notification email so renewal isn't a surprise outage.
- **Add SCIM provisioning** where the app supports it, so accounts are created and removed automatically (see [Lab 7](https://github.com/jasonroland-tech/okta-aws-identity-center)).
- **Require assignment** so only assigned users can get a token, and review assignments regularly.
- **Prefer OIDC for new custom apps;** keep SAML for vendor apps that require it.

More detail: [build log](docs/build-log.md).

---

## Lakeview Health identity lab series

| # | Lab | Focus |
| --- | --- | --- |
| 1 | [active-directory-lab](https://github.com/jasonroland-tech/active-directory-lab) | Active Directory domain in Azure |
| 2 | [hybrid-identity-lab](https://github.com/jasonroland-tech/hybrid-identity-lab) | AD to Entra ID with Cloud Sync |
| 3 | [identity-lifecycle-jml-lab](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) | Joiner, mover, leaver automation |
| 4 | [entra-conditional-access-lab](https://github.com/jasonroland-tech/entra-conditional-access-lab) | Conditional Access and break glass |
| 5 | **entra-saml-sso-lab** (this repo) | SAML single sign on |
| 6 | [okta-terraform-iac](https://github.com/jasonroland-tech/okta-terraform-iac) | Okta managed as code with Terraform |
| 7 | [okta-aws-identity-center](https://github.com/jasonroland-tech/okta-aws-identity-center) | Okta SSO and SCIM into AWS |
| 8 | [azure-rbac-policy-lab](https://github.com/jasonroland-tech/azure-rbac-policy-lab) | Azure RBAC, custom roles and Policy |
| 9 | [entra-pim-access-reviews-lab](https://github.com/jasonroland-tech/entra-pim-access-reviews-lab) | Just in time access and access reviews |
| 10 | [okta-identity-audit](https://github.com/jasonroland-tech/okta-identity-audit) | Okta identity audit with Python |
| 11 | [entra-workload-identities-lab](https://github.com/jasonroland-tech/entra-workload-identities-lab) | App registrations, managed identity and consent |
| 12 | [salesforce-access-automation](https://github.com/jasonroland-tech/salesforce-access-automation) | Salesforce provisioning with Okta Workflows (real work) |
| 13 | [okta-wordpress-oidc-migration](https://github.com/jasonroland-tech/okta-wordpress-oidc-migration) | WordPress SSO moved from SAML to OIDC (real work) |
| 14 | [okta-sendgrid-saml-sso](https://github.com/jasonroland-tech/okta-sendgrid-saml-sso) | SendGrid SSO with Okta SAML (real work) |

All names and data are fictional; tenant details are redacted.
