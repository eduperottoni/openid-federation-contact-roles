# OpenID Federation Contact Roles 1.0

This repository contains the "OpenID Federation Contact Roles" specification, an extension to OpenID Federation 1.1. It defines the `technical_contacts`, `support_contacts`, `administrative_contacts`, and `security_contacts` metadata parameters, which convey contacts for a specific role. Each role is a separate array of strings, so that Superiors can apply the standard metadata policy operators and the `metadata` Claim of Subordinate Statements to each role individually.

## Builds

The latest editors' draft can be viewed at
[https://eduperottoni.github.io/openid-federation-contact-roles/main.html](https://eduperottoni.github.io/openid-federation-contact-roles/main.html)

Branches can be viewed at
https://eduperottoni.github.io/contact-roles/{BRANCH-NAME}.html

## Build the HTML

```bash
docker run -v `pwd`:/data danielfett/markdown2rfc openid-federation-contact-roles-1_0.md
```

or simply `make`.

## Contact

For further information and to get involved, please read [CONTRIBUTING.md](CONTRIBUTING.md), open an issue, or write to the OpenID Connect Working Group list (openid-specs-ab@lists.openid.net).
