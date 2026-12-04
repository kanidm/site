---
title: Comparing Kanidm with other Services
---

## LLDAP

[LLDAP](https://github.com/nitnelave/lldap) is a similar project aiming for a small and easy to administer LDAP server
with a web administration portal. Both projects use the [Kanidm LDAP bindings](https://github.com/kanidm/ldap3), and
have many similar ideas.

The primary benefit of Kanidm over LLDAP is that Kanidm offers a broader set of "built in" features like OAuth2 and
OIDC. To use these from LLDAP, you need an external portal like Keycloak; in Kanidm these features are "built in."
However, a major strength of LLDAP is precisely that it offers "less," which may make it easier to administer and
deploy.

If Kanidm is too complex for your needs, you should check out LLDAP as a smaller alternative. If you want a project
which has a broader feature set out of the box, then Kanidm might be a better fit.

## 389-ds / OpenLDAP

Both [389-ds](https://www.port389.org) and [OpenLDAP](https://www.openldap.org/) are generic LDAP servers. This means
they only provide LDAP and you need to bring your own IDM components; you need your own OIDC portal, WebUI for self
service, command-line tools to administer the server, and more.

If you need the highest levels of customisation possible from your LDAP deployment, then these are probably better
alternatives. If you want a service that is easy to setup and focused on IDM, then Kanidm is a better choice.

Kanidm was originally inspired by many elements of both 389-ds and OpenLDAP. Already, Kanidm is as fast as (or faster
than) 389-ds for performance and scaling as a directory service.

## FreeIPA

[FreeIPA](https://www.freeipa.org) is another identity management service for Linux/Unix, and ships a huge number of
features including LDAP, Kerberos, DNS, a Certificate Authority, and more.

However, FreeIPA is a complex system, with a huge amount of parts and configuration. This adds a lot of resource
overhead and difficulty in administration.

Kanidm aims to have the feature-richness of FreeIPA, but without the resource and administration overhead. If you want a
complete IDM package, but in a lighter footprint and easier to manage, then Kanidm is probably for you. In testing with
3000 users + 1500 groups, Kanidm is 3 times faster for search operations and 5 times faster for modification and
addition of entries. (Your results may differ, but in our testing, Kanidm is generally much faster than FreeIPA).

## Keycloak

[Keycloak](https://keycloak.org) is an OIDC/OAuth2/SAML provider. It allows you to layer on WebAuthn to existing IDM
systems. Keycloak can operate as a standalone IDM, but generally works as a component attached to an existing LDAP
server or similar.

Keycloak requires a significant amount of configuration and experience to deploy. It allows high levels of customisation
to every detail of its authentication work flows, which makes it harder to start with in many cases.

Kanidm does NOT require Keycloak to provide services such as OAuth2; instead, it integrates many of Keycloak's features,
and aims to provide a simpler administration and deployment paradigm.

## Rauthy

[Rauthy](https://sebadob.github.io/rauthy/) is a minimal OIDC provider. It supports WebAuthn just like Kanidm - they
actually use our library for it!

Rauthy only provides support for OIDC and so is unable to support other use cases like RADIUS and unix authentication.

If you need a minimal OIDC-only provider, Rauthy is an excellent choice. If you need more features than Rauthy provides,
then Kanidm is an alternative.

## Authentik / Authelia / Zitadel

[Authentik](https://goauthentik.io/) is an IDM provider written in Python; [Authelia](https://www.authelia.com/) and
[Zitadel](https://zitadel.com/) are written in Go. All three are similar to Kanidm in the features they offer, but
notably, all have weaker support for Unix authentication and do not support the same level of authentication policy as
Kanidm. In particular, all three are missing WebAuthn Attestation.

All three use an external SQL server such as PostgreSQL. This can create a potential single source of failure and
performance limitation; in Kanidm, we opted to write our own high performance database and replication system instead,
based on our experience with enterprise LDAP servers.
