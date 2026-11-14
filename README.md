# Entra SAML SSO Lab: single sign on to a gallery app

> **Loom walkthrough (5 min):** _link coming soon_

Lab 5 of 5. **In progress.** Users from the Lakeview Health tenant sign in to a SAML app with their Entra account, with no separate password. Built with the Microsoft Entra SAML Toolkit gallery app.

## What this will prove

| Skill | Evidence |
| --- | --- |
| Federation with SAML 2.0 | Entra as the Identity Provider, the toolkit as the Service Provider |
| Certificate based trust | SAML signing certificate downloaded from Entra and uploaded to the app |
| Least privilege app access | Only assigned users and the `DYN-Clinical-Staff` group can open the app |
| Troubleshooting | Reply URL matching (AADSTS50011), reading the claims an app receives |

## How SAML works here

```
User ──> SAML Toolkit (Service Provider)
            │ "who are you?" (SAML request)
            ▼
         Microsoft Entra ID (Identity Provider)
            │ sign in + Conditional Access (MFA)
            ▼ signed SAML response to the Reply URL (ACS)
         SAML Toolkit checks the signature with Entra's certificate ──> signed in
```

## Steps

- [ ] Add Microsoft Entra SAML Toolkit from the gallery
- [ ] Assign Jason Roland and DYN-Clinical-Staff
- [ ] Basic SAML configuration (Reply URL, Sign on URL), download Certificate (Raw)
- [ ] Create the SSO configuration in the toolkit with the Login URL, Entra Identifier, Logout URL and certificate
- [ ] Update Entra with the toolkit's ACS URL and SP initiated login URL
- [ ] Test single sign on and capture the claims

## Lakeview Health identity lab series

A mock hospital built step by step. Each lab is its own repo with a short Loom walkthrough.

| # | Lab | Focus |
| --- | --- | --- |
| 1 | [active-directory-lab](https://github.com/jasonroland-tech/active-directory-lab) | Active Directory domain in Azure |
| 2 | [hybrid-identity-lab](https://github.com/jasonroland-tech/hybrid-identity-lab) | AD to Entra ID with Cloud Sync |
| 3 | [identity-lifecycle-jml-lab](https://github.com/jasonroland-tech/identity-lifecycle-jml-lab) | Joiner, mover, leaver automation |
| 4 | [entra-conditional-access-lab](https://github.com/jasonroland-tech/entra-conditional-access-lab) | Conditional Access and break glass |
| 5 | **entra-saml-sso-lab** (this repo) | SAML single sign on |
