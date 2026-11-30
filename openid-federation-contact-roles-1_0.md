%%%
title = "OpenID Federation Contact Roles 1.0 - draft 00"
abbrev = "openid-federation-contact-roles"
ipr = "none"
workgroup = "OpenID Connect Working Group"
keyword = ["security", "openid", "federation", "metadata", "contacts", "incident response"]
date = 2026-11-29T00:00:00Z

[seriesInfo]
name = "Internet-Draft"
value = "openid-federation-contact-roles-1_0"
status = "standard"
stream = "IETF"

[[author]]
initials = "E."
surname = "Perottoni"
fullname = "Eduardo Dani Perottoni"
organization = "Universidade Federal de Santa Catarina (UFSC)"
    [author.address]
    email = "edu.perottoni@gmail.com"

[[author]]
initials = "F."
surname = "Schardong"
fullname = "Frederico Schardong"
organization = "Universidade Federal de Santa Catarina (UFSC)"
    [author.address]
    email = "frederico.schardong@ufsc.br"
%%%

.# Abstract

This specification defines metadata parameters that convey contact information
categorized by role (technical, support, administrative, and security) for
Entities participating in an OpenID Federation. Each role is expressed as a
separate metadata parameter whose value is an array of strings, rather than as
a member of a JSON object, so that Superiors can apply the standard OpenID
Federation metadata policy operators, and the `metadata` Claim of Subordinate
Statements, to each role individually. The parameters are informational metadata
parameters applicable to any Entity Type, and are registered for use in OAuth 2.0
and OpenID Connect metadata.

{mainmatter}

# Introduction {#introduction}

OpenID Federation [@!OpenID.Federation] defines the `contacts` metadata parameter
as a JSON array of strings representing contact persons at an Entity. The values
may contain names, e-mail addresses, descriptions, phone numbers, or other
information, but they carry no indication of the purpose for which each contact
is meant to be used.

Multilateral federations need to distinguish contacts by role. The most important
case is federated security incident response. The Security Incident Response
Trust Framework for Federated Identity (Sirtfi) [@Sirtfi] relies on every
participating Entity publishing a security contact in its metadata, so that
incident responders in other organizations can reach the right team quickly.
Federations based on SAML 2.0 [@SAML2Meta] have long expressed contact roles with
the `contactType` attribute of the `md:ContactPerson` element (`technical`,
`support`, `administrative`, `billing`, and `other`), complemented by the REFEDS
Security Contact Metadata Extension [@REFEDS.SecurityContact]. Federations moving
from SAML 2.0 to OpenID Federation, or operating both, currently have no
interoperable way to express the same information in OpenID Federation metadata.
A translator from SAML 2.0 metadata has to collapse all contacts into `contacts`,
losing their roles.

This specification closes that gap by defining one metadata parameter per
contact role:

* `technical_contacts`
* `support_contacts`
* `administrative_contacts`
* `security_contacts`

Each parameter is an array of strings, exactly like `contacts`. Defining one
parameter per role, instead of turning `contacts` into a JSON object keyed by
role, is a deliberate choice. The reasons are detailed in (#rationale).

## Requirements Notation and Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in BCP 14 [@!RFC2119] [@!RFC8174]
when, and only when, they appear in all capitals, as shown here.

## Terminology

This specification uses the terms "Entity", "Entity Configuration", "Entity
Statement", "Entity Type", "Federation Operator", "Immediate Superior",
"Intermediate Entity", "Leaf Entity", "Resolved Metadata", "Subordinate
Statement", "Superior", "Trust Anchor", "Trust Chain", and "Trust Mark" as
defined by OpenID Federation 1.1 [@!OpenID.Federation].

This specification also defines the following term:

Contact Role
: The purpose for which a contact is published, such as handling technical
  issues, supporting End-Users, handling administrative matters, or responding
  to security incidents.

# Contact Role Metadata Parameters {#parameters}

This section defines metadata parameters that convey contacts for a specific
Contact Role. They are informational metadata parameters in the sense of
Section 5.2.2 of [@!OpenID.Federation] and MAY be present in the metadata of any
Entity Type, including `federation_entity`. Their values follow the same syntax
and conventions as the `contacts` parameter defined in that section. Like
`contacts`, they are also registered for use in OAuth 2.0 and OpenID Connect
metadata, as described in (#iana).

`technical_contacts`
: OPTIONAL. JSON array with one or more strings representing ways to contact the
  people or teams responsible for technical matters concerning the Entity, such
  as the operation of its software and systems, its protocol configuration, its
  keys, or network issues.

`support_contacts`
: OPTIONAL. JSON array with one or more strings representing ways to contact the
  people or teams that provide support to the End-Users of the Entity, such as a
  help desk.

`administrative_contacts`
: OPTIONAL. JSON array with one or more strings representing ways to contact the
  people or teams responsible for non-technical matters concerning the Entity,
  such as federation membership, contractual and policy matters, attribute
  release, privacy, and compliance with federation policies and Trust Mark
  requirements.

`security_contacts`
: OPTIONAL. JSON array with one or more strings representing ways to contact the
  people or teams responsible for responding to security incidents concerning
  the Entity, such as a Computer Security Incident Response Team (CSIRT).
  E-mail addresses published in this parameter SHOULD accept messages from
  outside the organization of the Entity, since federated security incidents
  cross organizational boundaries.

When these parameters appear in the `federation_entity` metadata of a Trust
Anchor or an Intermediate Entity, they represent the contacts, for the
corresponding Contact Role, of the organization operating that Entity.

## Relationship to the contacts Parameter {#relationship}

This specification does not change the definition of `contacts`. Entities MAY
continue to publish `contacts`, and MAY include in it values that also appear in
the role-specific parameters.

Consumers MUST NOT infer a Contact Role from the presence of a value in
`contacts`. When a consumer needs a contact for a specific Contact Role and the
corresponding parameter is absent from the Resolved Metadata, the consumer MAY
use the values of `contacts`, keeping in mind that those contacts may not be
prepared to handle requests for that role.

Entities that need to remain interoperable with consumers that do not implement
this specification SHOULD continue to publish `contacts`.

## Additional Contact Roles {#additional-roles}

Other specifications MAY define parameters for additional Contact Roles. To keep
the vocabulary predictable, such parameters SHOULD be named `<role>_contacts`,
SHOULD follow the syntax of `contacts` and the rules in (#relationship), and
SHOULD be registered in the registries listed in (#iana).

# Design Rationale {#rationale}

This section is non-normative.

An alternative for Contact Roles parameters would be a single JSON object keyed
by role, either by redefining
`contacts` or in a new parameter, as in
`"contacts": {"technical": ["ops@rp.example.edu"], "security": ["csirt@example.edu"]}`,
or an array of objects such as
`[{"role": "security", "value": "csirt@example.edu"}]`. This specification
rejects both.

First, `contacts` is an array of strings in [@!OpenID.Federation], [@RFC7591],
and [@OpenID.Registration], and is registered with that type in the IANA OAuth
registries [@IANA.OAuth.Parameters], so an extension cannot change its type
without breaking existing producers, consumers, and policies.

Second, a `metadata_policy` addresses only top-level parameters (Section 6.1.2 of
[@!OpenID.Federation]), and the standard operators cannot act on members of an
object-valued parameter (Section 6.1.3.1 of [@!OpenID.Federation]). `essential`
only checks that the parameter is present, so it cannot require a security
contact; `add`, `subset_of`, and `superset_of` do not support object values and
produce a policy error; and `value`, `default`, and `one_of` act on the whole
object, with optional support for objects (Section 6.1.3.1.8 of
[@!OpenID.Federation]). For an array of objects, support in `add`, `subset_of`,
and `superset_of` is optional and depends on comparing objects, and `essential`
still cannot require a given role. With one array of strings per role, all of
these operators are mandatory to support and work as expected.

Third, the `metadata` Claim of a Subordinate Statement overrides parameters by
name (Section 3 of [@!OpenID.Federation]). With a single object, a Superior
asserting a verified security contact would replace every other role; with
separate parameters, it overrides only the role it vouches for.

Finally, addressing object members would require a new path operator
(Section 6.1.3.2 of [@!OpenID.Federation]), with its own path syntax and merging
rules, listed in `metadata_policy_crit`. Such an operator has been discussed but
not specified, and resolvers without it would misread the
policy or reject the Trust Chain. Separate parameters avoid this, and follow the
approach OpenID Federation already uses for variants of a parameter, such as the
language-tagged `organization_name#pt-BR` (Section 14 of [@!OpenID.Federation]).

# Privacy Considerations {#privacy}

Entity Configurations and Subordinate Statements are publicly accessible. Contact
values that identify individuals are personal data in many jurisdictions.
Values SHOULD therefore identify a function or team (for example,
`security@example.edu`) rather than an individual. This minimizes the personal
data exposed, and keeps the contacts valid when staff change. Entities SHOULD publish only the Contact Roles that the federations they
participate in actually need.

Published addresses can be harvested and receive unsolicited messages. Operators
of contact addresses can filter such messages, but SHOULD ensure that filtering
does not prevent legitimate incident reports from reaching security contacts.

# Security Considerations {#security}

## Authenticity of Contacts

Contact values in an Entity Configuration are signed by the Entity, but they are
self-asserted. An Entity can publish an address it does not control, for
instance to misdirect incident reports or to direct unsolicited messages to a
third party. Federation Operators SHOULD verify contacts when registering
Entities, and MAY assert verified values in the `metadata` Claim of Subordinate
Statements.

Consumers SHOULD take contacts from the Resolved Metadata of a validated Trust
Chain, and not from an Entity Configuration that has not been validated. Incident
reports can contain sensitive information, and an attacker who can present an
unvalidated Entity Configuration could otherwise receive them.

## Reachability

A contact that cannot be reached defeats the purpose of publishing it.
Federation Operators SHOULD periodically verify that published contacts, and in
particular security contacts, are reachable. Requirements of this kind can be
attached to the issuance and renewal of Trust Marks.

## Confidentiality of Incident Communication

E-mail does not provide confidentiality by default. Security contacts that
expect to receive sensitive information SHOULD make the means of protecting it
available, for example by publishing encryption keys. Entities MAY additionally
publish a security.txt file [@RFC9116], whose `Encryption` field serves this
purpose.

## Social Engineering

Messages that arrive at published contacts and claim to come from federation
partners can be forged. Recipients SHOULD verify unexpected requests through a
contact obtained independently, for example the security contact of the
claimed sender as found in its Resolved Metadata.

# IANA Considerations {#iana}

The parameters defined in (#parameters) apply to the `federation_entity` Entity
Type by virtue of this specification. For the other Entity Types, OpenID
Federation for OpenID Connect [@!OpenID.Federation.Connect] makes applicable the
parameters registered in the IANA registries below. Following the approach used
for `contacts`, which is registered in the "OAuth Authorization Server Metadata"
and "OAuth Protected Resource Metadata" registries by [@!OpenID.Federation] and in
the "OAuth Dynamic Client Registration Metadata" registry by [@!RFC7591], this
specification registers the Contact Role parameters in all three registries
[@IANA.OAuth.Parameters].

## OAuth Authorization Server Metadata Registration

This specification registers the following metadata names in the IANA "OAuth
Authorization Server Metadata" registry established by [@!RFC8414].

* Metadata Name: `technical_contacts`
* Metadata Description: Array of strings representing ways to contact people
  responsible for technical matters concerning this authorization server,
  typically email addresses
* Change Controller: OpenID Foundation Artifact Binding Working Group -
  openid-specs-ab@lists.openid.net
* Specification Document(s): (#parameters) of this specification

<!-- next registration entry -->

* Metadata Name: `support_contacts`
* Metadata Description: Array of strings representing ways to contact people
  providing support to End-Users of this authorization server, typically email
  addresses
* Change Controller: OpenID Foundation Artifact Binding Working Group -
  openid-specs-ab@lists.openid.net
* Specification Document(s): (#parameters) of this specification

<!-- next registration entry -->

* Metadata Name: `administrative_contacts`
* Metadata Description: Array of strings representing ways to contact people
  responsible for non-technical matters concerning this authorization server,
  typically email addresses
* Change Controller: OpenID Foundation Artifact Binding Working Group -
  openid-specs-ab@lists.openid.net
* Specification Document(s): (#parameters) of this specification

<!-- next registration entry -->

* Metadata Name: `security_contacts`
* Metadata Description: Array of strings representing ways to contact people
  responsible for responding to security incidents concerning this
  authorization server, typically email addresses
* Change Controller: OpenID Foundation Artifact Binding Working Group -
  openid-specs-ab@lists.openid.net
* Specification Document(s): (#parameters) of this specification

## OAuth Dynamic Client Registration Metadata Registration

This specification registers the following client metadata names in the IANA
"OAuth Dynamic Client Registration Metadata" registry established by
[@!RFC7591].

* Client Metadata Name: `technical_contacts`
* Client Metadata Description: Array of strings representing ways to contact
  people responsible for technical matters concerning this client, typically
  email addresses
* Change Controller: OpenID Foundation Artifact Binding Working Group -
  openid-specs-ab@lists.openid.net
* Specification Document(s): (#parameters) of this specification

<!-- next registration entry -->

* Client Metadata Name: `support_contacts`
* Client Metadata Description: Array of strings representing ways to contact
  people providing support to End-Users of this client, typically email
  addresses
* Change Controller: OpenID Foundation Artifact Binding Working Group -
  openid-specs-ab@lists.openid.net
* Specification Document(s): (#parameters) of this specification

<!-- next registration entry -->

* Client Metadata Name: `administrative_contacts`
* Client Metadata Description: Array of strings representing ways to contact
  people responsible for non-technical matters concerning this client, typically
  email addresses
* Change Controller: OpenID Foundation Artifact Binding Working Group -
  openid-specs-ab@lists.openid.net
* Specification Document(s): (#parameters) of this specification

<!-- next registration entry -->

* Client Metadata Name: `security_contacts`
* Client Metadata Description: Array of strings representing ways to contact
  people responsible for responding to security incidents concerning this
  client, typically email addresses
* Change Controller: OpenID Foundation Artifact Binding Working Group -
  openid-specs-ab@lists.openid.net
* Specification Document(s): (#parameters) of this specification

## OAuth Protected Resource Metadata Registration

This specification registers the following metadata names in the IANA "OAuth
Protected Resource Metadata" registry established by [@!RFC9728].

* Metadata Name: `technical_contacts`
* Metadata Description: Array of strings representing ways to contact people
  responsible for technical matters concerning this protected resource,
  typically email addresses
* Change Controller: OpenID Foundation Artifact Binding Working Group -
  openid-specs-ab@lists.openid.net
* Specification Document(s): (#parameters) of this specification

<!-- next registration entry -->

* Metadata Name: `support_contacts`
* Metadata Description: Array of strings representing ways to contact people
  providing support to End-Users of this protected resource, typically email
  addresses
* Change Controller: OpenID Foundation Artifact Binding Working Group -
  openid-specs-ab@lists.openid.net
* Specification Document(s): (#parameters) of this specification

<!-- next registration entry -->

* Metadata Name: `administrative_contacts`
* Metadata Description: Array of strings representing ways to contact people
  responsible for non-technical matters concerning this protected resource,
  typically email addresses
* Change Controller: OpenID Foundation Artifact Binding Working Group -
  openid-specs-ab@lists.openid.net
* Specification Document(s): (#parameters) of this specification

<!-- next registration entry -->

* Metadata Name: `security_contacts`
* Metadata Description: Array of strings representing ways to contact people
  responsible for responding to security incidents concerning this protected
  resource, typically email addresses
* Change Controller: OpenID Foundation Artifact Binding Working Group -
  openid-specs-ab@lists.openid.net
* Specification Document(s): (#parameters) of this specification

{backmatter}

<reference anchor="OpenID.Federation" target="https://openid.net/specs/openid-federation-1_1.html">
  <front>
    <title>OpenID Federation 1.1</title>
    <author initials="R." surname="Hedberg" fullname="Roland Hedberg"><organization>independent</organization></author>
    <author initials="M.B." surname="Jones" fullname="Michael B. Jones" role="editor"><organization>Self-Issued Consulting</organization></author>
    <author initials="G." surname="De Marco" fullname="Giuseppe De Marco"><organization>independent</organization></author>
    <author initials="A.Å." surname="Solberg" fullname="Andreas Åkre Solberg"><organization>Sikt</organization></author>
    <author initials="J." surname="Bradley" fullname="John Bradley"><organization>Yubico</organization></author>
    <author initials="V." surname="Dzhuvinov" fullname="Vladimir Dzhuvinov"><organization>Connect2id</organization></author>
    <date day="5" month="May" year="2026"/>
  </front>
</reference>

<reference anchor="OpenID.Registration" target="https://openid.net/specs/openid-connect-registration-1_0.html">
  <front>
    <title>OpenID Connect Dynamic Client Registration 1.0 incorporating errata set 2</title>
    <author initials="N." surname="Sakimura" fullname="Nat Sakimura"><organization>NAT.Consulting</organization></author>
    <author initials="J." surname="Bradley" fullname="John Bradley"><organization>Yubico</organization></author>
    <author initials="M.B." surname="Jones" fullname="Michael B. Jones"><organization>Self-Issued Consulting</organization></author>
    <date day="15" month="December" year="2023"/>
  </front>
</reference>

<reference anchor="RFC2119" target="https://www.rfc-editor.org/info/rfc2119">
  <front>
    <title>Key words for use in RFCs to Indicate Requirement Levels</title>
    <author initials="S." surname="Bradner" fullname="S. Bradner"/>
    <date year="1997" month="March"/>
  </front>
  <seriesInfo name="BCP" value="14"/>
  <seriesInfo name="RFC" value="2119"/>
  <seriesInfo name="DOI" value="10.17487/RFC2119"/>
</reference>

<reference anchor="RFC8174" target="https://www.rfc-editor.org/info/rfc8174">
  <front>
    <title>Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words</title>
    <author initials="B." surname="Leiba" fullname="B. Leiba"/>
    <date year="2017" month="May"/>
  </front>
  <seriesInfo name="BCP" value="14"/>
  <seriesInfo name="RFC" value="8174"/>
  <seriesInfo name="DOI" value="10.17487/RFC8174"/>
</reference>

<reference anchor="RFC7591" target="https://www.rfc-editor.org/info/rfc7591">
  <front>
    <title>OAuth 2.0 Dynamic Client Registration Protocol</title>
    <author initials="J." surname="Richer" fullname="J. Richer" role="editor"/>
    <author initials="M." surname="Jones" fullname="M. Jones"/>
    <author initials="J." surname="Bradley" fullname="J. Bradley"/>
    <author initials="M." surname="Machulak" fullname="M. Machulak"/>
    <author initials="P." surname="Hunt" fullname="P. Hunt"/>
    <date year="2015" month="July"/>
  </front>
  <seriesInfo name="RFC" value="7591"/>
  <seriesInfo name="DOI" value="10.17487/RFC7591"/>
</reference>

<reference anchor="RFC9116" target="https://www.rfc-editor.org/info/rfc9116">
  <front>
    <title>A File Format to Aid in Security Vulnerability Disclosure</title>
    <author initials="E." surname="Foudil" fullname="E. Foudil"/>
    <author initials="Y." surname="Shafranovich" fullname="Y. Shafranovich"/>
    <date year="2022" month="April"/>
  </front>
  <seriesInfo name="RFC" value="9116"/>
  <seriesInfo name="DOI" value="10.17487/RFC9116"/>
</reference>

<reference anchor="OpenID.Federation.Connect" target="https://openid.net/specs/openid-federation-connect-1_1.html">
  <front>
    <title>OpenID Federation for OpenID Connect 1.1</title>
    <author initials="R." surname="Hedberg" fullname="Roland Hedberg"><organization>independent</organization></author>
    <author initials="M.B." surname="Jones" fullname="Michael B. Jones" role="editor"><organization>Self-Issued Consulting</organization></author>
    <author initials="G." surname="De Marco" fullname="Giuseppe De Marco"><organization>independent</organization></author>
    <author initials="A.Å." surname="Solberg" fullname="Andreas Åkre Solberg"><organization>Sikt</organization></author>
    <author initials="J." surname="Bradley" fullname="John Bradley"><organization>Yubico</organization></author>
    <author initials="V." surname="Dzhuvinov" fullname="Vladimir Dzhuvinov"><organization>Connect2id</organization></author>
    <date day="5" month="May" year="2026"/>
  </front>
</reference>

<reference anchor="RFC8414" target="https://www.rfc-editor.org/info/rfc8414">
  <front>
    <title>OAuth 2.0 Authorization Server Metadata</title>
    <author initials="M." surname="Jones" fullname="M. Jones"/>
    <author initials="N." surname="Sakimura" fullname="N. Sakimura"/>
    <author initials="J." surname="Bradley" fullname="J. Bradley"/>
    <date year="2018" month="June"/>
  </front>
  <seriesInfo name="RFC" value="8414"/>
  <seriesInfo name="DOI" value="10.17487/RFC8414"/>
</reference>

<reference anchor="RFC9728" target="https://www.rfc-editor.org/info/rfc9728">
  <front>
    <title>OAuth 2.0 Protected Resource Metadata</title>
    <author initials="M.B." surname="Jones" fullname="M.B. Jones"/>
    <author initials="P." surname="Hunt" fullname="P. Hunt"/>
    <author initials="A." surname="Parecki" fullname="A. Parecki"/>
    <date year="2025" month="April"/>
  </front>
  <seriesInfo name="RFC" value="9728"/>
  <seriesInfo name="DOI" value="10.17487/RFC9728"/>
</reference>

<reference anchor="IANA.OAuth.Parameters" target="https://www.iana.org/assignments/oauth-parameters">
  <front>
    <title>OAuth Parameters</title>
    <author><organization>IANA</organization></author>
    <date/>
  </front>
</reference>

<reference anchor="SAML2Meta" target="https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf">
  <front>
    <title>Metadata for the OASIS Security Assertion Markup Language (SAML) V2.0</title>
    <author initials="S." surname="Cantor" fullname="Scott Cantor"><organization>Internet2</organization></author>
    <author initials="J." surname="Moreh" fullname="Jahan Moreh"><organization>Sigaba</organization></author>
    <author initials="R." surname="Philpott" fullname="Rob Philpott"><organization>RSA Security</organization></author>
    <author initials="E." surname="Maler" fullname="Eve Maler"><organization>Sun Microsystems</organization></author>
    <date month="March" year="2005"/>
  </front>
  <seriesInfo name="OASIS Standard" value="saml-metadata-2.0-os"/>
</reference>

<reference anchor="REFEDS.SecurityContact" target="https://refeds.org/metadata/contactType/security">
  <front>
    <title>Security Contact Metadata Extension Schema</title>
    <author><organization>REFEDS</organization></author>
    <date day="25" month="April" year="2016"/>
  </front>
</reference>

<reference anchor="Sirtfi" target="https://refeds.org/wp-content/uploads/2022/08/Sirtfi-v2.pdf">
  <front>
    <title>A Security Incident Response Trust Framework for Federated Identity (Sirtfi) Version 2</title>
    <author><organization>REFEDS Sirtfi Working Group</organization></author>
    <date month="July" year="2022"/>
  </front>
</reference>

# Examples {#examples}

The following examples show a Relying Party `https://rp.example.edu`, member of a
national federation operated by the Intermediate Entity `https://ia.example.net`,
which is in turn a Subordinate of the inter-federation Trust Anchor
`https://ta.example.org`. Only the Entity Statement payloads are shown, and key
material is abbreviated.

## Entity Configuration of the Relying Party

~~~ json
{
  "iss": "https://rp.example.edu",
  "sub": "https://rp.example.edu",
  "iat": 1763251200,
  "exp": 1763337600,
  "jwks": {
    "keys": [
      { "kty": "EC", "crv": "P-256", "kid": "rp-fed-1",
        "x": "f83OJ3D2xF1Bg8vub9tLe1gHMzV76e8Tus9uPHvRVEU",
        "y": "x_FEzRu9m36HLN_tue659LNpXW6pCyStikYjKIWI5a0" }
    ]
  },
  "authority_hints": ["https://ia.example.net"],
  "metadata": {
    "openid_relying_party": {
      "client_registration_types": ["automatic"],
      "redirect_uris": ["https://rp.example.edu/callback"],
      "organization_name": "Example University Library",
      "contacts": ["ops@rp.example.edu", "csirt@example.edu"],
      "technical_contacts": ["ops@rp.example.edu"],
      "support_contacts": ["helpdesk@example.edu"],
      "administrative_contacts": ["library-it@example.edu"],
      "security_contacts": ["csirt@example.edu"]
    }
  }
}
~~~

## Entity Configuration of the Intermediate Entity

~~~ json
{
  "iss": "https://ia.example.net",
  "sub": "https://ia.example.net",
  "iat": 1763251200,
  "exp": 1763337600,
  "jwks": {
    "keys": [
      { "kty": "EC", "crv": "P-256", "kid": "ia-fed-1",
        "x": "MKBCTNIcKUSDii11ySs3526iDZ8AiTo7Tu6KPAqv7D4",
        "y": "4Etl6SRW2YiLUrN5vfvVHuhp7x8PxltmWWlbbM4IFyM" }
    ]
  },
  "authority_hints": ["https://ta.example.org"],
  "metadata": {
    "federation_entity": {
      "organization_name": "Example National Federation",
      "federation_fetch_endpoint": "https://ia.example.net/fetch",
      "federation_list_endpoint": "https://ia.example.net/list",
      "contacts": ["federation@example.net"],
      "technical_contacts": ["federation-ops@example.net"],
      "administrative_contacts": ["federation@example.net"],
      "security_contacts": ["csirt@federation.example.net"]
    }
  }
}
~~~

## Subordinate Statement Issued by the Trust Anchor about the Intermediate Entity

The Trust Anchor requires a security contact for every Relying Party, OpenID
Provider, and Federation Entity below it, and asserts the security contact of
the Intermediate Entity that it verified during registration:

~~~ json
{
  "iss": "https://ta.example.org",
  "sub": "https://ia.example.net",
  "iat": 1763251200,
  "exp": 1763337600,
  "jwks": {
    "keys": [
      { "kty": "EC", "crv": "P-256", "kid": "ia-fed-1",
        "x": "MKBCTNIcKUSDii11ySs3526iDZ8AiTo7Tu6KPAqv7D4",
        "y": "4Etl6SRW2YiLUrN5vfvVHuhp7x8PxltmWWlbbM4IFyM" }
    ]
  },
  "metadata": {
    "federation_entity": {
      "security_contacts": ["csirt@federation.example.net"]
    }
  },
  "metadata_policy": {
    "openid_relying_party": {
      "security_contacts": { "essential": true }
    },
    "openid_provider": {
      "security_contacts": { "essential": true }
    },
    "federation_entity": {
      "security_contacts": { "essential": true }
    }
  }
}
~~~

## Resolved Metadata

Resolving the Trust Chain of the Relying Party yields the following
`openid_relying_party` metadata, which satisfies the policy of the Trust Anchor:

~~~ json
{
  "client_registration_types": ["automatic"],
  "redirect_uris": ["https://rp.example.edu/callback"],
  "organization_name": "Example University Library",
  "contacts": ["ops@rp.example.edu", "csirt@example.edu"],
  "technical_contacts": ["ops@rp.example.edu"],
  "support_contacts": ["helpdesk@example.edu"],
  "administrative_contacts": ["library-it@example.edu"],
  "security_contacts": ["csirt@example.edu"]
}
~~~

# Open Issues {#open-issues}

This section is to be removed before publication as a final specification.

1. Value format. Should values be URIs (`mailto:`, `tel:`, `https:`), which are
   unambiguous and machine-actionable, instead of strings following the
   conventions of `contacts`?
2. Billing contacts. SAML 2.0 defines `contactType="billing"`. Is a
   `billing_contacts` parameter needed by any federation?
3. Additional roles. Should a Contact Role for privacy matters (for example, a
   data protection officer) be defined, given the requirements of data
   protection legislation and of codes of conduct for service providers?
4. Structured contacts. Names and encryption keys of contacts cannot be
   expressed in an array of strings. Is a structured representation needed, and
   if so, should it be a separate parameter so as to keep the policy properties
   described in (#rationale)?

# Acknowledgements {#Acknowledgements}

This specification builds on the work of the REFEDS Sirtfi Working Group on
security contacts in SAML 2.0 metadata, and on the contact practices of research
and education identity federations.

[[ To be completed. ]]

# Notices {#Notices}

Copyright (c) 2026 The OpenID Foundation.

The OpenID Foundation (OIDF) grants to any Contributor, developer, implementer,
or other interested party a non-exclusive, royalty free, worldwide copyright
license to reproduce, prepare derivative works from, distribute, perform and
display, this Implementers Draft, Final Specification, or Final Specification
Incorporating Errata Corrections solely for the purposes of (i) developing
specifications, and (ii) implementing Implementers Drafts, Final Specifications,
and Final Specification Incorporating Errata Corrections based on such
documents, provided that attribution be made to the OIDF as the source of the
material, but that such attribution does not indicate an endorsement by the
OIDF.

The technology described in this specification was made available from
contributions from various sources, including members of the OpenID Foundation
and others. Although the OpenID Foundation has taken steps to help ensure that
the technology is available for distribution, it takes no position regarding the
validity or scope of any intellectual property or other rights that might be
claimed to pertain to the implementation or use of the technology described in
this specification or the extent to which any license under such rights might or
might not be available; neither does it represent that it has made any
independent effort to identify any such rights. The OpenID Foundation and the
contributors to this specification make no (and hereby expressly disclaim any)
warranties (express, implied, or otherwise), including implied warranties of
merchantability, non-infringement, fitness for a particular purpose, or title,
related to this specification, and the entire risk as to implementing this
specification is assumed by the implementer. The OpenID Intellectual Property
Rights policy (found at openid.net) requires contributors to offer a patent
promise not to assert certain patent claims against other contributors and
against implementers. OpenID invites any interested party to bring to its
attention any copyrights, patents, patent applications, or other proprietary
rights that may cover technology that may be required to practice this
specification.

# Document History {#History}

[[ To be removed from the final specification ]]

-00

* Initial draft.
