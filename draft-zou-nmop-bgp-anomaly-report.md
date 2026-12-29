---
###
# Internet-Draft Markdown Template
#
# Rename this file from draft-todo-yourname-protocol.md to get started.
# Draft name format is "draft-<yourname>-<workgroup>-<name>.md".
#
# For initial setup, you only need to edit the first block of fields.
# Only "title" needs to be changed; delete "abbrev" if your title is short.
# Any other content can be edited, but be careful not to introduce errors.
# Some fields will be set automatically during setup if they are unchanged.
#
# Don't include "-00" or "-latest" in the filename.
# Labels in the form draft-<yourname>-<workgroup>-<name>-latest are used by
# the tools to refer to the current version; see "docname" for example.
#
# This template uses kramdown-rfc: https://github.com/cabo/kramdown-rfc
# You can replace the entire file if you prefer a different format.
# Change the file extension to match the format (.xml for XML, etc...)
#
###
title: "An Information Model for Reporting BGP Routing Anomalies"
abbrev: "Reporting BGP Routing Anomalies"
category: info

docname: draft-zou-nmop-bgp-anomaly-report-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: Network Management Operations Working Group
keyword:
  - BGP
  - routing anomalies
  - network management
venue:
  group: Network Management Operations (NMOP)
  type: Working Group
  mail: nmop@ietf.org
  arch: https://mailarchive.ietf.org/arch/browse/nmop/
  github: zq-star/info-model
  latest: https://zq-star.github.io/info-model/draft-00/draft-zou-nmop-bgp-anomaly-report.html

author:
 -
    fullname: Qian Zou
    initials: Q.
    surname: Zou
    organization: Zhongguancun Laboratory
    city: Beijing
    country: China
    email: zouqian@zgclab.edu.cn
 -
    fullname: Ke Xu
    initials: K.
    surname: Xu
    organization: Tsinghua University
    city: Beijing
    country: China
    email: xuke@tsinghua.edu.cn
 -
    fullname: Xiaoliang Wang
    initials: X.
    surname: Wang
    organization: Tsinghua University
    city: Beijing
    country: China
    email: wangxiaoliang0623@foxmail.com

normative:
  RFC4271:
informative:
  RFC3339:
  RFC3444:
  RFC5398:
  RFC5737:
  RFC6811:
  RFC7854:
  RFC7908:
  RFC8481:
  RFC9582:
  RFC9940:
  NMOP-ARCH: I-D.ietf-nmop-network-anomaly-architecture
  NMOP-LIFE: I-D.ietf-nmop-network-anomaly-lifecycle
  NMOP-SEM: I-D.ietf-nmop-network-anomaly-semantics
  NMOP-INC: I-D.ietf-nmop-network-incident-yang
  DIAG: I-D.kosuru-nmop-incident-diagnosis-yang

...

--- abstract

Operators comparing reports of Border Gateway Protocol (BGP) routing
anomalies need to know which routes changed, what each reporting
system flagged, and which observations support each finding. Reports
that list routes, findings, and checks separately can obscure these
relationships.

This document defines an information model for reporting BGP routing
anomalies. It describes event information, routing changes, detection
findings, and supporting evidence. It specifies how to associate a
finding with the change it concerns and with the evidence supporting
it, independently of the detection method or report format.

--- middle

# Introduction {#intro}

A network operator may receive reports about the same IP prefix from
several monitoring systems. One system may group related routing
changes into an event. Another may report each change separately.
Even when the systems observed the same routes, different ways of
grouping the information can make it hard to compare their findings.

## Motivation {#motivation}

Suppose a report lists a change of origin autonomous system (AS)
and a suspected route leak for the same prefix. It also lists a
route origin validation result and a sequence of inferred AS
relationships. An operator reviewing the report needs to know
whether the two findings concern the same routing change, which
route was validated, and which part of the AS path prompted the
leak finding.

A report that preserves these associations lets the operator review
the two findings independently. It also lets the operator determine
whether two reports differ in the routes observed, the checks performed,
or the interpretation of the results.

## Scope {#scope}

This document describes reports in which a system compares a previous
route with a new route. Each route includes a prefix and an AS path.
The model covers changes for the same prefix and comparisons involving
different prefixes, such as a covering prefix and a more specific
prefix. The model excludes withdrawals for which no pair of routes is
available.

Following the distinction in {{RFC3444}}, this document defines an
information model. The choice of data representation, exchange
protocol, and storage format is left to implementations. The model
does not change BGP, prescribe a detection algorithm or threshold,
or determine how operators respond to a finding.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

The terms BGP route, IP prefix, and AS path follow {{RFC4271}}.
The term anomaly is used as in {{RFC9940}}. The following terms
are defined for use in this document.

BGP routing anomaly report:
: Information about one or more suspected BGP routing anomalies,
  organized by anomaly event for review by a recipient.

Anomaly event:
: A set of routing changes that a reporting system groups together
  for review. This grouping can span multiple observation times.
  It is distinct from the instantaneous Event in {{RFC9940}} and
  does not imply that the changes share a cause.

Routing change:
: A comparison of a newly observed route with a previously observed
  route used as its reference. The observation time of the change
  is the time at which the new route was observed.

Detection finding:
: An assessment that a particular routing change exhibits a
  suspected type of anomaly.

Supporting evidence:
: An observation or check result that helps explain a particular
  finding. It can concern the previous route, the new route, or
  the comparison between them.

# Relationship to Existing Work {#related}

## Network Anomaly and Incident Management {#network-management}

{{NMOP-ARCH}} describes a framework for network anomaly detection.
{{NMOP-LIFE}} describes the lifecycle of relevant network states.
{{NMOP-SEM}} provides a vocabulary for symptoms, including those
associated with BGP updates and withdrawals. These concepts help an
operator describe a symptom and its operational context.

{{NMOP-INC}} addresses the management of network incidents.
{{DIAG}} describes how diagnostic assessments relate evidence to
hypotheses about probable causes. A BGP routing anomaly report can
inform such an assessment even when the operator has yet to identify
an incident or a probable cause.

This model describes the routing detail an operator can examine in
that context. For example, a symptom can indicate a change in
reachability. A routing anomaly report can show which prefix and AS
path were observed before and after the change and which route was
the subject of a validation result.

## BGP Monitoring and Routing Information {#bgp-monitoring}

The BGP Monitoring Protocol (BMP) {{RFC7854}} gives applications
access to route views and updates from BGP speakers. A reporting
system can compare routes drawn from these views and describe its
findings using this model. The same model applies to observations
obtained from other sources.

# Information Model for Reporting BGP Routing Anomalies {#model}

## Model Overview {#overview}

A report describes an anomaly event in terms of four kinds of
information. The arrows in {{report-model}} show how these relate
within the event.

~~~ ascii-art
+-----------------------+                 +-----------------------+
|   Event Information   |---summarizes--->|    Routing Changes    |
+-----------------------+                 +-----------------------+
                                                      ^
                                                      |
                                                      | concern
                                                      |
+-----------------------+                 +-----------------------+
|  Supporting Evidence  |----supports---->|  Detection Findings   |
+-----------------------+                 +-----------------------+
~~~
{: #report-model title="Relationships within a BGP Routing Anomaly Event" artwork-align="center"}

Event information summarizes the routing changes in the event.
Each detection finding concerns a particular routing change.
Supporting evidence explains why the system reported that finding.
A report can preserve these associations by grouping related
information or by using explicit references.

For example, a recipient reviewing a suspected route leak can follow
the finding to the affected route pair and examine the AS relationships
that led to the finding. Other checks on the same route pair may
support a different finding, as illustrated in {{example}}.

## Event Information {#event}

{{event-fields}} describes the information shared by all changes in
an event. In {{event-fields}} and {{change-fields}}, "Core" identifies
the information that describes the event or change. "Optional"
identifies details that the reporting system can omit.

| Element | Description | Use |
|:--------|:------------|:----|
| Event identifier | Identifies the event within the report. | Core |
| Start time | Earliest observation time in the event. | Core |
| End time | Latest observation time in the event. | Core |
| Prefix group count | Number of distinct prefix pairs. | Optional |
| Routing change count | Number of changes in the event. | Optional |
{: #event-fields title="Event Information"}

The interval covers the reported observations and can differ from
the duration of a service disruption. For a single change, the
start and end times are equal.

A prefix group consists of changes with the same previous prefix and
the same new prefix. The order of the two prefixes matters. The
counts can be derived from the changes. A change with two findings
contributes only once to the routing change count.

## Routing Changes {#changes}

The core observations for each change are the time the new route
was observed and the two routes being compared. {{change-fields}}
also lists two optional results of analyzing that pair of routes.

| Element | Description | Use |
|:--------|:------------|:----|
| Observation time | Time the new route was observed. | Core observation |
| Previous route | Earlier IP prefix and full AS path. | Core observation |
| New route | New IP prefix and full AS path. | Core observation |
| Path difference value | Measure of how the two paths differ. | Optional analysis |
| Candidate AS or prefix | An AS or prefix for further review. | Optional analysis |
{: #change-fields title="Information for Each Routing Change"}

For example, a system that receives an update for a prefix can
compare the announced route with the route previously held for
that prefix. It reports the update's observation time once. The
previous route supplies the comparison value. The report need
not include the time at which that route was first seen.

Each prefix includes its prefix length. The two prefixes can be
identical, or the new prefix can be more specific than the previous
one. In the latter case, the covering route can remain available.
The AS path preserves segment boundaries, segment types, AS order
within sequences, and repeated AS numbers.

A report can include either or both optional items once per
routing change, even when the system reports no finding. The scale
of the path difference value depends on the comparison method.
A candidate AS or prefix indicates where to investigate without
assigning responsibility.

## Detection Findings {#findings}

Each finding identifies the suspected anomaly for a particular
routing change. A change can have one finding, several findings,
or none. A change without a finding can provide context for other
changes in the event. The absence of a finding does not establish
that a route is legitimate.

Examples of findings include the following.

* An anomalous origin AS change. The system considers the change
  of origin unexpected for the prefix in question.

* A suspected route leak. The observed propagation may have
  exceeded the intended scope of the route {{RFC7908}}.

* Suspected AS path forgery. The system questions whether the
  AS path reflects the propagation of the route.

* A possible Route Origin Authorization (ROA) configuration error.
  The system suspects that an authorization fails to reflect the
  intended origination of the prefix. {{RFC9582}} describes ROAs.

These examples illustrate the meaning of a finding. Reporting
systems can use different classifications and detection methods.

## Supporting Evidence {#evidence}

For each finding, a report can give the observations and checks
that support it. Each item of evidence makes clear what was
examined and what the system observed. Its scope can be the
previous route, the new route, or a comparison of both routes.

For example, a Resource Public Key Infrastructure (RPKI) route
origin validation result concerns a prefix and its origin AS
{{RFC6811}} {{RFC8481}}. An Invalid result for the new route
says nothing about the state of the previous route. A comparison
of the organizations associated with the two origins concerns
both routes.

Other examples include a check against an Internet Routing Registry
(IRR) route object, WHOIS registration information, inferred AS
relationships, and a comparison with previously observed paths.
For example, a report might indicate that an AS adjacency in the
new path has not appeared in the reporting system's routing history.
A second system with different coverage may have observed that
adjacency before.

A report can present evidence shared by several findings once if
the recipient can identify which findings it supports. Omitted
evidence implies neither a successful nor a failed check.

# Example of a BGP Routing Anomaly Report {#example}

This fictional example illustrates two findings for one routing
change. The prefix and AS numbers come from the documentation
ranges in {{RFC5737}} and {{RFC5398}}. The time, routes, organizational
affiliations, AS relationships, and validation results are invented
for this example.

**Event information.** Event 1 contains one routing change for
203.0.113.0/24. Its start and end times coincide with the
observation time of the change.

**Routing change.** At 2024-04-15T10:00:00Z, the reporting system
observed a new route to the same prefix and compared it with the
route it had previously stored. The timestamp uses the format in
{{RFC3339}}.

Previous AS path:
: `64496 64497 64498`

New AS path:
: `64496 64497 64500 64499`

The timestamp belongs to the new observation. The rightmost AS
in each sequence is the origin AS. To follow the propagation of
the announcement from its origin, read each path from right to left.

**Detection findings and supporting evidence.** Each row in
{{example-findings}} gives a separate finding for this change
and the evidence supporting it.

| Detection finding | What was checked | Supporting evidence |
|:------------------|:-----------------|:--------------------|
| Anomalous origin AS change | Previous and new origins | The origin ASes belong to different organizations. For this prefix, origin validation returned Valid for AS64498 and Invalid for AS64499. |
| Suspected route leak | New AS path | AS64500 appears to have learned the route from one provider (AS64499) and advertised it to another (AS64497). |
{: #example-findings title="Two Findings for One Routing Change"}

The first finding concerns who originated the route. The second
depends on the inference that AS64499 and AS64497 both provide
transit to AS64500, as in {{Section 3.1 of RFC7908}}. If that
inference is incorrect, the reason for suspecting a leak falls
away. The origin validation results remain unchanged.

# Security Considerations {#security}

A routing anomaly report can influence operational decisions.
A forged report, a stale observation, or evidence associated with
the wrong route could lead an operator to filter legitimate routes.
Recipients should verify the source and integrity of a report,
check the observation interval, and corroborate findings before
changing routing policy. Authentication of a sender alone cannot
establish the accuracy of its findings.

AS paths, exact observation times, and details of validation checks
can reveal routing relationships, monitoring coverage, or internal
policy. In combination, they may identify a network even after its
AS number has been replaced. Operators sharing reports across
administrative boundaries should restrict access to the intended
recipients and disclose only the detail needed for review. If a
report is redacted, the remaining evidence should still be associated
with the correct routes and findings.

The exchange mechanism is responsible for protecting reports in
transit. Implementations storing reports should protect them against
unauthorized disclosure and modification.

# IANA Considerations {#iana}

This document has no IANA actions.

--- back

# Acknowledgments
{:numbered="false"}

The authors thank the contributors to {{NMOP-ARCH}}, {{NMOP-LIFE}},
and {{NMOP-SEM}} for their work on network anomaly detection and
management.
