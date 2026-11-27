<picture>
  <source media="(max-width: 640px)" srcset="assets/banner-mobile.png">
  <img src="assets/banner.png" width="1200" alt="Microsoft Entra ID illustrated Conditional Access guide by Nisar Muhammad">
</picture>

# Microsoft Entra ID — 8 Must-Have Conditional Access Configurations

**Prepared by Nisar Muhammad**  
**Instagram [@nisarmohammed](https://www.instagram.com/nisarmohammed/)**  
Version 1.0.0

**[Download the complete illustrated beginner PDF guide](docs/Microsoft-Entra-Conditional-Access-Beginners-Guide.pdf?raw=true)** · **[Read the PDF on GitHub](docs/Microsoft-Entra-Conditional-Access-Beginners-Guide.pdf)** · **[v1.0.0 release](https://github.com/nisarnis-prog/Microsoft-Entra-Must-Have-Conditional-Access-Policies-Guide/releases/tag/v1.0.0)**

A step-by-step guide for junior identity, system and Microsoft 365 administrators. It covers six Conditional Access policy examples and two practices for recovery and safe deployment.

> **Start with a pilot.** Confirm licensing, permissions and two independently protected emergency access accounts before making changes. Check each policy in Report-only before controlled enforcement.

## Eight configurations

| Configuration | Scope |
|---|---|
| [**01 Require MFA**](assets/feature-cards/01.png) | Require independent proof before access. |
| [**02 Admin protection**](assets/feature-cards/02.png) | Require a phishing-resistant authentication strength. |
| [**03 Block legacy authentication**](assets/feature-cards/03.png) | Find old client dependencies before blocking them. |
| [**04 Browser persistence**](assets/feature-cards/04.png) | Control session persistence on shared devices. |
| [**05 Sign-in frequency**](assets/feature-cards/05.png) | Choose a suitable reauthentication interval. |
| [**06 Location restrictions**](assets/feature-cards/06.png) | Evaluate public network and country signals. |
| [**07 Emergency access**](assets/feature-cards/07.png) | Protect and test two independent recovery identities. |
| [**08 Report-only deployment**](assets/feature-cards/08.png) | Review likely impact before a controlled pilot. |

<details><summary>View illustrated configuration cards</summary>

<img width="340" src="assets/feature-cards/01.png" alt="Require MFA. Require independent proof before access.">
<img width="340" src="assets/feature-cards/02.png" alt="Admin protection. Require a phishing-resistant authentication strength.">
<img width="340" src="assets/feature-cards/03.png" alt="Block legacy authentication. Find old client dependencies before blocking them.">
<img width="340" src="assets/feature-cards/04.png" alt="Browser persistence. Control session persistence on shared devices.">
<img width="340" src="assets/feature-cards/05.png" alt="Sign-in frequency. Choose a suitable reauthentication interval.">
<img width="340" src="assets/feature-cards/06.png" alt="Location restrictions. Evaluate public network and country signals.">
<img width="340" src="assets/feature-cards/07.png" alt="Emergency access. Protect and test two independent recovery identities.">
<img width="340" src="assets/feature-cards/08.png" alt="Report-only deployment. Review likely impact before a controlled pilot.">

</details>

## Recommended implementation order

1. Confirm the tenant, pilot users and licenses. Record the existing policy baseline.
2. Prepare and test independently protected emergency access accounts.
3. Register pilot MFA and phishing-resistant credentials. Validate client and location dependencies.
4. Create one Report-only policy at a time. Review sign-in results and test actual session behavior under controlled pilot enforcement.
5. Expand in stages and keep a verified rollback path.

## Passkey implementation

The guide separates administrator method policy, end-user registration and Conditional Access enforcement. It compares device-bound and synced passkeys, Authenticator passkeys, FIDO2 hardware keys, Windows Hello for Business and multifactor certificate-based authentication.

## Licensing and prerequisites

Verify Conditional Access Administrator permissions and Microsoft Entra ID P1 or equivalent licensing for affected users. Risk-based Conditional Access needs appropriate Identity Protection entitlement. Check the guide’s matrix for plan and feature distinctions, and review Security Defaults before migration.

## Guide contents and previews

Foundations, licensing matrix, pilot preparation, eight implementation chapters, Passkey registration, rollback, troubleshooting and a final checklist.

The figures are simulated interface illustrations based on Microsoft documentation.

![Illustrated authentication strength selection](assets/screenshots/admin-strength.png)

![Illustrated Conditional Access decision flow](assets/diagrams/policy-flow.png)

## Troubleshooting

- Unexpected block — inspect the Conditional Access tab and identify the exact applied policy.
- Missing passkey option — check group membership, method policy, self-service registration and platform support.
- Incorrect location — check public egress, VPN and the named location definition.
- Repeated prompts — compare applicable session policies and client sign-in behavior.

## Official Microsoft references

[Microsoft Learn references](references/Microsoft-Official-References.md), verified 28 November 2026.

## Safety, User Responsibilities and Liability

This independent educational resource is provided for informational purposes and is not affiliated with or endorsed by Microsoft. Use it only on tenants you are authorized to administer. Obtain organizational approval and verify your permissions, licensing and compliance obligations before making changes.

Review and document existing settings. Use a non-production tenant or controlled pilot first. Prepare independently protected emergency access accounts and test recovery before enforcing policies. Conditional Access changes can lock out administrators, restrict legitimate access and disrupt applications or services.

You are responsible for backups, configuration records, credentials, rollout, monitoring, recovery and rollback, and for complying with organizational security requirements and applicable laws. Microsoft products and interface labels can change. Compatibility with every tenant or client is not guaranteed.

The guide is provided as is, without warranty of any kind, express or implied. To the extent permitted by applicable law, the author and copyright holder disclaim liability for claims, damages or other liability arising from the guide or its use. The CC BY 4.0 terms apply.

See the [full disclaimer](DISCLAIMER.md) and [security reporting guidelines](SECURITY.md).

## License

Copyright © 2026 Nisar Muhammad. The original guide and original illustrations are available under [Creative Commons Attribution 4.0 International](LICENSE). Share or adapt them with attribution, a license link and clear indication of changes. The package contains no deployable code. Microsoft and other third-party trademarks and materials are excluded from the license grant.

## Author

Prepared by Nisar Muhammad · [Instagram @nisarmohammed](https://www.instagram.com/nisarmohammed/)

[Changelog](CHANGELOG.md)
