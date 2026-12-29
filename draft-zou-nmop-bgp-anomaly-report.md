---
title: "An Information Model for BGP Routing Anomaly Reports"
abbrev: "BGP Routing Anomaly Reports"
category: info

docname: draft-zou-nmop-bgp-anomaly-report-latest
submissiontype: IETF
number:
date:
v: 3
area: "Operations and Management"
workgroup: "Network Working Group"
keyword:
  - BGP
  - routing anomalies
  - network management
venue:
  group: Network Management Operations (NMOP)
  type: Working Group
  mail: nmop@ietf.org
  arch: https://mailarchive.ietf.org/arch/browse/nmop/

author:
  - fullname: Qian Zou
    initials: Q.
    surname: Zou
    organization: Zhongguancun Laboratory
    city: Beijing
    country: China
    email: zouqian@zgclab.edu.cn
  - fullname: Ke Xu
    initials: K.
    surname: Xu
    organization: Tsinghua University
    city: Beijing
    country: China
    email: xuke@tsinghua.edu.cn
  - fullname: Xiaoliang Wang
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

Operators who receive reports of Border Gateway Protocol (BGP) routing
anomalies often need to compare observations from several sources.
Reports can differ in how they group routing changes, describe the
routes involved, and present the reasons for a finding. These
differences can make it difficult to review an event across systems
or administrative domains.

This document defines an information model for BGP routing anomaly
reports. It describes event information, routing changes, detection
findings, and supporting evidence. The model provides common semantics
for sharing and reviewing reports independently of the detection
method, report encoding, or transport.

--- middle

# Introduction {#intro}

A change in the origin autonomous system (AS) of an IP prefix can be
visible along several AS paths. One monitoring system might summarize
the change by listing the prefix and the two origin ASes. Another
might present several pairs of paths, each with an observation time
and a set of validation results. An operator comparing these reports
needs to determine which observations concern the same change of
origin and what led each system to flag it.

## Motivation {#motivation}

Consider an operator who receives a report that lists two paths and
a route origin validation result of Invalid. The operator needs to
know which path was seen first and which combination of prefix and
origin AS was evaluated. A result for the previous route and a result
for its replacement lead to different questions about the change.

The problem also arises when a single event covers several routing
changes. A summary that lists all the affected prefixes and all the
findings together can leave the recipient unable to tell which
finding applies to which change. The recipient may then need access
to the original monitoring system to interpret the report.

With a common description, an operator can compare the observations
reported by two systems and ask whether a disagreement comes from
different routes, different checks, or different interpretations of
the same evidence.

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

# Terminology {#terms}

This document uses the terms BGP route, IP prefix, and AS path as
defined in {{RFC4271}}.
The use of anomaly is consistent with {{RFC9940}}. The following
terms describe information within a report.

BGP routing anomaly report:
: A collection of one or more events that a reporting system
  presents for review.

Anomaly event:
: A group of routing changes that the reporting system considers
  related. The grouping expresses the system's view of the event.
  It does not establish a common cause.

Routing change:
: A comparison of a previous route and a new route at a reported
  observation time. The order of the two routes is significant.

Detection finding:
: An assessment by the reporting system that a routing change
  exhibits a particular type of suspected anomaly.

Supporting evidence:
: Information that the reporting system supplies to explain a
  finding. It can concern the previous route, the new route, or
  the comparison of the two.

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

# BGP Routing Anomaly Report Information Model {#model}

## Model Overview {#overview}

{{report-model}} shows the scope of each part of the report. An event
groups one or more routing changes. Each change can have zero or more
findings, each with its own optional evidence.

<figure anchor="report-model">
<name>Information Model for BGP Routing Anomaly Reports</name>
<artset>
<artwork type="svg" align="center"><svg xmlns="http://www.w3.org/2000/svg" version="1.2" baseProfile="tiny" width="520" height="413" viewBox="0 0 780 620">
<title>Information Model for BGP Routing Anomaly Reports</title>
<desc>A report contains one or more anomaly events. For each event, the report gives the event identifier, start and end times, and one or more routing changes. A change has an observation time, a previous route and a new route, each with its prefix and AS path. It may have zero or more detection findings. A finding can include zero or more items of supporting evidence.</desc>
<rect width="780" height="620" x="0" y="0" fill="white"/>
<g stroke="black" fill="white" stroke-width="1.8">
<rect x="16" y="16" width="748" height="588"/>
<path d="M16 74 H764"/>
<rect x="38" y="96" width="704" height="486"/>
<rect x="60" y="190" width="660" height="370"/>
<rect x="82" y="358" width="616" height="180"/>
<rect x="104" y="444" width="572" height="72"/>
</g>
<g stroke="black" fill="none" stroke-width="1.2">
<path d="M82 268 H698 M390 268 V340"/>
</g>
<g fill="black" font-family="sans-serif">
<text x="390" y="54" text-anchor="middle" font-weight="bold" font-size="25">BGP Routing Anomaly Report</text>
<g font-weight="bold" font-size="22">
<text x="60" y="131">Event Information</text>
<text x="82" y="225">Routing Change</text>
<text x="104" y="393">Detection Finding</text>
<text x="126" y="474">Supporting Evidence</text>
</g>
<g font-size="18" text-anchor="end">
<text x="720" y="131">1..* events per report</text>
<text x="698" y="225">1..* per event</text>
<text x="676" y="393">0..* per change</text>
<text x="654" y="474">0..* per finding</text>
</g>
<g font-size="19">
<text x="60" y="162">Event identifier, start time, end time</text>
<text x="82" y="254">Observation time</text>
<text x="104" y="423">Type of suspected anomaly</text>
<text x="126" y="502">For example, a route origin validation result</text>
</g>
<g font-size="19" text-anchor="middle">
<text x="236" y="296" font-weight="bold">Previous Route</text>
<text x="544" y="296" font-weight="bold">New Route</text>
<text x="236" y="326">Prefix and AS path</text>
<text x="544" y="326">Prefix and AS path</text>
</g>
</g>
</svg></artwork>
<artwork type="ascii-art" align="center">
+----------------------------------------------------------+
|               BGP Routing Anomaly Report                 |
+----------------------------------------------------------+
| +------------------------------------------------------+ |
| | Event Information             1..* events per report | |
| | Event identifier, start time, end time               | |
| | +--------------------------------------------------+ | |
| | | Routing Change                    1..* per event | | |
| | | Observation time                                 | | |
| | |--------------------------------------------------| | |
| | |     Previous Route     |        New Route        | | |
| | |   Prefix and AS path   |    Prefix and AS path   | | |
| | | +----------------------------------------------+ | | |
| | | | Detection Finding            0..* per change | | | |
| | | | Type of suspected anomaly                    | | | |
| | | | +------------------------------------------+ | | | |
| | | | | Supporting Evidence     0..* per finding | | | | |
| | | | | E.g., a route origin validation result   | | | | |
| | | | +------------------------------------------+ | | | |
| | | +----------------------------------------------+ | | |
| | +--------------------------------------------------+ | |
| +------------------------------------------------------+ |
+----------------------------------------------------------+
</artwork>
</artset>
</figure>

In the figure, `1..*` means one or more and `0..*` means zero or
more. The boxes show the scope of the information. An implementation
can use nesting, references, or a table to preserve that scope.

When a report is regrouped for display or translated into another
representation, a reader needs to be able to recover the event, the
ordered route pair, and the observation time for each change, as well
as the findings and evidence that apply to it. For example, a table
can state a common finding once if it identifies the rows to which
that finding applies. {{example}} illustrates this convention.

## Event Information {#event}

Event information lets a recipient refer to a group of observations
and select the time interval to examine. The reporting system
determines which changes belong together. Two systems can report
overlapping observations under different event identifiers.

| Element | Meaning within the report |
|:--------|:--------------------------|
| Event identifier | Identifies the event within this report. |
| Start time | Earliest observation time among the changes in the event. |
| End time | Latest observation time among the changes in the event. |
{: #event-fields title="Event Information"}

An event with a single observation has equal start and end times.
The interval describes the observations included in the report.
It gives no indication of when a service was disrupted or restored.
A recipient comparing reports uses a common time basis and takes
account of the precision of the reported times.

An event summary can also give the number of routing changes and the
number of distinct ordered pairs of previous and new prefixes. Each
change contributes once to the first count, even if it has multiple
findings. Repeated observations of the same prefix pair contribute
once to the second count.

## Routing Changes {#changes}

A routing change includes an observation time and two routes. The
observation time is when the reporting system observed the new route
for this comparison. The previous route supplies the point of
comparison. Retaining both prefixes makes it possible to distinguish
a change for a given prefix from the appearance of a more specific
route within it.

| Element | Information conveyed |
|:--------|:---------------------|
| Observation time | Time associated with this observation of the new route. |
| Previous route | Previous IP prefix, including prefix length, and complete AS path. |
| New route | New IP prefix, including prefix length, and complete AS path. |
{: #change-fields title="Information for Each Routing Change"}

The AS path preserves segment types and boundaries, the order of
AS numbers in sequences, and any repeated AS numbers. A comparison of origin ASes alone loses
changes elsewhere in the path. The origin AS of a route is distinct
from the BGP ORIGIN attribute.

A more specific route can coexist with its covering route. In that
case, the order of the pair indicates the comparison the system made.
It does not imply withdrawal of the covering route.

Reports can group changes by the ordered pair of prefixes. Changes
within the group retain their individual observation times, paths,
findings, and evidence.

Two details are optional. A path difference value can describe the
comparison. A candidate AS or prefix can guide further examination.
The meaning and scale of a path difference value depend on the method
that produced it. Values from different methods may be incomparable.
A candidate for examination carries no attribution of responsibility.

## Detection Findings {#findings}

Each finding names a type of suspected anomaly for a particular
routing change. A classification expresses the reporting system's
assessment. Other systems can classify the same observation
differently.

Examples of findings include the following.

* An anomalous origin AS change. The system considers the change
  from one origin AS to another unexpected for the prefixes involved.

* A suspected route leak. The system considers the observed
  propagation of a route potentially inconsistent with its intended
  scope, as discussed in {{RFC7908}}.

* Suspected AS path forgery. The system questions whether the AS
  path reflects the propagation of the route.

* A possible Route Origin Authorization (ROA) configuration error.
  The system suspects that an authorization fails to reflect the
  intended origination of the prefix. {{RFC9582}} describes ROAs.

The list is illustrative. When two findings concern the same change,
their evidence can differ. A report preserves each finding separately
so that a recipient can review them independently.

A routing change can be included without a finding. For example,
it may provide context for another change in the event. An empty set
of findings makes no assertion about whether the route is legitimate
or whether a particular check was performed.

## Supporting Evidence {#evidence}

An item of supporting evidence describes an observation or a check
that contributed to a particular finding. It identifies what was
examined and the result. Its meaning depends on whether it concerns
the previous route, the new route, or their comparison. This scope
can be clear from the description itself.

A Resource Public Key Infrastructure (RPKI) route origin validation
result concerns a prefix and its origin AS {{RFC6811}} {{RFC8481}}.
For instance, Invalid for the new route says nothing about the
validation state of the previous route. It also leaves open whether
the route or an authorization was misconfigured.

Other evidence can include an Internet Routing Registry (IRR) route
object comparison, WHOIS registration information, inferred AS
business relationships, or an AS adjacency missing from the system's
routing history. An adjacency absent from one system's history may
be visible to a system with different coverage.

Evidence is optional for each finding. Its absence implies neither a
successful nor a failed check. A report can present shared evidence
once if it makes clear which findings the evidence supports.

# Example of a BGP Routing Anomaly Report {#example}

This example uses the model in {{model}} to describe a change in
the origin AS of a prefix. All values are illustrative. The prefix
and AS numbers come from the documentation ranges in {{RFC5737}}
and {{RFC5398}}, respectively.

**Event information.** Event 1 covers two changes for one prefix. The
observation interval starts at
2024-04-15T10:00:00Z and ends at 2024-04-15T10:00:30Z. The timestamps
use the format in {{RFC3339}}.

**Routing changes.** The previous and new prefixes are both
203.0.113.0/24 in each row of {{example-paths}}. Times are in UTC on
15 April 2024. Each path consists of a single AS sequence, with the
origin AS on the right.

| Time (UTC) | Previous AS path | New AS path |
|:-----------|:-----------------|:------------|
| 10:00:00 | 64496 64497 64498 | 64496 64497 64499 |
| 10:00:30 | 64500 64497 64498 | 64500 64497 64499 |
{: #example-paths title="Routing Changes for 203.0.113.0/24"}

**Detection findings.** For each of the two changes, the reporting
system identifies an anomalous origin AS change from AS64498 to
AS64499.

**Supporting evidence.** The following evidence applies to the
finding for each row.

* The reporting system associates AS64498 and AS64499 with different
  organizations.
* Route origin validation for the new route (203.0.113.0/24,
  AS64499) returns Invalid.
* The origin AS in the IRR route object examined for 203.0.113.0/24
  differs from AS64499.

Both observations retain their own paths and times. A recipient can
review the common finding against either pair of routes.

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
