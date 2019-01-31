# APIGW Porting Notes

## APIC - Two Gateway Options

Starting with version `API Connect 2018`, there are two options for Gateways.

(1) DataPower Gateway - v5 compatible

This Gateway is compatible with APIC v5, and therefore after the migration from v5 to v2018 there is no further need to modify the API.

(2) DataPower API Gateway

This is a new Gateway available in APIC 2018.  It provides many improvements in interface, performance, debugability, etc.  It is not fully backwards compatible.  After migrating from APIC v5 to APIC v2018, you have the option of staying with the `v5c` Gateway or of porting your API to the `apigw`.  If you choose to port your API to take advantage of the API Gateway features, this document has some helpful notes for things to think about during your porting process.

## APIGW - High-Level Design

APIGW was redesigned and reimplemented "from scratch" to have improved interfaces for easier API Development, debug, performance, etc.  In most ways it is compatible with v5c, but these improvements necessitate porting.

Here are some high-level examples (see below for lower-level details):
- **Programming model improved in non-compatible ways**
   - v5c is request/response (old SOAP model), APIGW is "horseshoe" flow so natively supports 0/1/many backends
   - Explicit configuration - WYSIWYG - v5c had implicit behaviors which were hard to understand/configure/measure-performance - APIGW makes them explicit so that the user has a much easier time of understanding what's going on --- but that means they need to port
   - OAuth is usable in the assembly which gives much more programming flexibility but thus changes the way OAuth data is available in the API Context variables.
- **Performance improved in many non-compatible ways**
   - almost every policy reimplemented "from scratch", which means that unspecified behavior is different.  Users making use of APIC-defined behavior would be ok, but users making use of properties that depend on the underlying implementation would find them no longer available.  In general, the documented data in the API Context is much superior to what had been available in v5c, however the undocumented accidental data is missing.
   - Streaming by default - but that means you don't have a buffered copy of data to work with unless you disable the streaming or explicitly save a copy in your assembly.
- **Many bugs fixed in non-compatible ways:**
   - APIGW is much more spec-compliant, for example with the CORS and Badgerfish specifications, which means it's less conformant with v5c.
   - Lots of inconsistencies and bugs resolved.  For example, some places where v5c had two ways of doing things with different behaviors in corner cases, APIGW has only one way which is explicitly configurable for the corner cases.
- **Security improved in many non-compatible ways**
   - Code injection - v5c had multiple ways to do things, some of which allowed dynamic code from clients to be run, if the assembly author allowed it.  APIGW leaves ways for all of that flexibility, but in ways that doesn't allow code injection even when the assembly author is using the dynamism.
   - Token management across the cluster which requires configuring a token-mgmt cluster separate from the GW-cluster.  Native OAuth providers now contain their own personal token secret.  Etc.


