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
  RFC3444:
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

The route to a prefix can change several times during an
observation interval. A finding associated only with the prefix
leaves the operator to determine which change prompted it. Even
when the change is clear, the operator needs to know which route
each check examined. For example, a check on the origin autonomous
system (AS) may concern the previous route or the new route.

A single change can also give rise to several findings. If a report
lists all the evidence for the event together, the recipient may
have to infer which checks support each finding. Preserving these
associations lets operators review findings independently and
determine whether differences between reports arise from the routes
observed, the checks performed, or the interpretation of the results.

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

A BGP routing anomaly report describes one or more anomaly events.
For each event, the model describes event information, routing
changes, detection findings, and supporting evidence.
{{report-model}} shows how these four categories of information
relate within an event.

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

A recipient can start with a finding, identify the pair of routes
it concerns, and examine the evidence for that finding. Conversely,
a recipient comparing the two routes can identify all findings
about that change, even if the event includes other changes for the
same prefix.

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
counts can be derived from the changes. Each change counts once,
regardless of the number of findings associated with it.

## Routing Changes {#changes}

The core observations for each change are the time the new route
was observed and the two routes being compared. {{change-fields}}
also lists two optional results of analyzing that pair of routes.

| Element | Description | Use |
|:--------|:------------|:----|
| Observation time | Time the new route was observed. | Core |
| Previous route | Earlier IP prefix and full AS path. | Core |
| New route | New IP prefix and full AS path. | Core |
| Path difference value | Measure of how the two paths differ. | Optional |
| Candidate AS or prefix | An AS or prefix for further review. | Optional |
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
{{RFC6811}} {{RFC8481}}. When the origin changes, the report
indicates which origin was validated. A comparison of the
organizations associated with the two origins concerns both routes.

Other evidence can include checks against Internet Routing Registry
(IRR) route objects, WHOIS registration information, inferred AS
relationships, and comparisons with previously observed paths.
For a suspected route leak, identifying the sequence of AS
relationships in question lets a recipient review the relevant
part of the path.

The interpretation of a check can depend on the reporting system's
coverage. For example, an AS adjacency that is new to one system
may already appear in another system's routing history.

A report can present evidence shared by several findings once if
the recipient can identify which findings it supports. Omitted
evidence implies neither a successful nor a failed check.

# Security Considerations {#security}

Associating evidence with the wrong route or finding can lead an
operator to filter a legitimate route. For example, after a change
of origin AS, a recipient might mistakenly apply a validation result
for the previous route to the new route. Forged or outdated
information can lead to similar errors. Before changing routing
policy, operators should verify the source and integrity of the
information, check the observation interval, and corroborate the
finding against the relevant routing data.

AS paths, precise observation times, and details of validation
checks can reveal routing relationships, monitoring coverage, or
internal policies. Systems that exchange or store this information
should protect it against unauthorized disclosure and modification.
Operators sharing information across administrative boundaries
should limit access to the intended recipients and disclose only
the details needed for review. When redacting information, they
should preserve the associations between the remaining evidence,
findings, and routing changes.

# IANA Considerations {#iana}

This document has no IANA actions.

--- back

# Acknowledgments
{:numbered="false"}

The authors thank the contributors to {{NMOP-ARCH}}, {{NMOP-LIFE}},
and {{NMOP-SEM}} for their work on network anomaly detection and
management.
