# Entra SAML SSO Lab: single sign on to a gallery app

> **Loom walkthrough (5 min):** _link coming soon_

Lab 5 of 5. Users from the Lakeview Health tenant sign in to a SAML app with their Entra account, with no separate password. Built with the **Microsoft Entra SAML Toolkit** gallery app, a free test app Microsoft provides for practicing SAML.

## What this proves

| Skill | Evidence |
| --- | --- |
| Federation with SAML 2.0 | Entra as the Identity Provider (IdP), the toolkit as the Service Provider (SP) |
| Certificate based trust | Entra's token signing certificate uploaded to the app so it can verify every login |
| Least privilege app access | Only Jason Roland and the `DYN-Clinical-Staff` dynamic group are assigned |
| Configuring a vendor app | Followed the vendor's guide, then swapped in the app's own unique ACS and sign on URLs |
| Conditional Access in front of SSO | Sign ins to the app still pass through [Lab 4](https://github.com/jasonroland-tech/entra-conditional-access-lab)'s MFA policy |

## How SAML works here

```
User ──> SAML Toolkit (Service Provider)
            │ "who are you?" (SAML request)
            ▼
         Microsoft Entra ID (Identity Provider)
            │ sign in + Conditional Access (MFA)
            ▼ signed SAML response, posted to the Reply URL (ACS)
         SAML Toolkit checks the signature with Entra's certificate ──> signed in
```

## Configuration

| Setting | Value | Where it came from |
| --- | --- | --- |
| Identifier (Entity ID) | `https://samltoolkit.azurewebsites.net` | Set by the gallery app |
| Reply URL (ACS) | `https://samltoolkit.azurewebsites.net/SAML/Consume/<id>` | The toolkit, after creating its SSO configuration |
| Sign on URL | `https://samltoolkit.azurewebsites.net/SAML/Login/<id>` | The toolkit, after creating its SSO configuration |
| Claims | givenname, surname, emailaddress, name, NameID = UPN | Entra defaults |
| Signing certificate | Certificate (Raw), valid 3 years | Downloaded from Entra, uploaded to the toolkit |

## How I built it

1. **Added the app** from the Entra gallery.
   ![App added](screenshots/01-saml-toolkit-added.png)
2. **Assigned access** to Jason Roland and `DYN-Clinical-Staff`, so new Clinical hires get the app automatically and leavers lose it ([Lab 3](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab)).
   ![Assigned](screenshots/02-users-and-groups-assigned.png)
3. **Set up SAML in Entra** with the URLs from the vendor's configuration guide and downloaded the signing certificate. Tenant specific URLs are covered in the screenshot.
   ![SAML config](screenshots/03-saml-config-step49.png)
4. **Set up the app side:** registered a matching user, then created the toolkit's SSO configuration with Entra's Login URL, Identifier, Logout URL and the certificate. The toolkit returned its own unique ACS and sign on URLs.
   ![Toolkit config](screenshots/04-toolkit-sp-config-created.png)
5. **Pasted those URLs back into Entra** so the Reply URL matches exactly.
6. **Tested SP initiated SSO:** started at the app's login page, was sent to Microsoft to sign in, and came back signed in without the toolkit password.
   ![SP initiated login](screenshots/05-sp-initiated-login-page.png)
   ![Signed in](screenshots/06-signed-in-via-sso.png)

## Lessons learned

- **The SAML URLs always come from the app's side.** The vendor's guide, the app's own SSO settings page, or its metadata file. Entra and Okta never invent them.
- **The Reply URL must match exactly.** The toolkit listens at a URL unique to each configuration. A mismatch gives `AADSTS50011` (reply URL does not match), the most common SAML ticket.
- **SAML trust has two halves.** Entra trusts the app's URLs; the app trusts Entra's certificate. Both sides have to be configured, and the certificate has an expiry date worth tracking.
- **The app still needs to know the user.** The toolkit matches the incoming NameID (email) to a registered user, the same way real apps need a matching account or just in time provisioning.

## Lakeview Health identity lab series

A mock hospital built step by step. Each lab is its own repo with a short Loom walkthrough.

| # | Lab | Focus |
| --- | --- | --- |
| 1 | [active-directory-lab](https://github.com/jasonroland-tech/active-directory-lab) | Active Directory domain in Azure |
| 2 | [hybrid-identity-lab](https://github.com/jasonroland-tech/hybrid-identity-lab) | AD to Entra ID with Cloud Sync |
| 3 | [identity-lifecycle-jml-lab](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) | Joiner, mover, leaver automation |
| 4 | [entra-conditional-access-lab](https://github.com/jasonroland-tech/entra-conditional-access-lab) | Conditional Access and break glass |
| 5 | **entra-saml-sso-lab** (this repo) | SAML single sign on |
