---
title: Fractional path segments in BGPsec
category: std

docname: draft-marenamat-idr-frac-bgpsec-path-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Routing"
workgroup: "Inter-Domain Routing"
keyword:
 - bgpsec
 - fractional
 - as path
venue:
  group: "Inter-Domain Routing"
  type: "Working Group"
  mail: "idr@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/idr/"
  github: "marenamat/ietf-draft-marenamat-idr-frac-bgpsec-path"
  latest: "https://marenamat.github.io/ietf-draft-marenamat-idr-frac-bgpsec-path/draft-marenamat-idr-frac-bgpsec-path.html"

author:
  - fullname: "Maria Matejka"
    organization: CZ.NIC
    street: Milesovska 1136/5
    city: Praha
    code: 13000
    country: Czechia
    email:
    - maria.matejka@nic.cz
    - ietf.org@jmq.cz

normative:
  RFC8205: bgpsec

informative:
  RFC4271: bgp
  RFC6483: roa
  I-D.sidrops-aspa-verification: aspa

...

--- abstract

The technique of repeating one's own AS number inside the AS_PATH attribute
is too coarse in some cases, and is prone to subsequent deletion further on the
way.

This document updates RFC 8205 by defining an extension for the BGPsec_PATH
attribute allowing to interpret the pCount field as a non-integer value.

--- middle

# Introduction {#intro}

There has always been an operational need to signal the external priority of a
certain path, transitively through multiple further autonomous systems. This
has been traditionally achieved by duplicating the own ASN multiple times
inside the AS_PATH attribute, often called Path Stuffing.

Stuffed paths are often prone to hijacking by shorter paths. That is, fortunately,
becoming a solved problem by deploying ROA {{-roa}} and ASPA {{-aspa}}.

It is also prone to getting unstuffed by subsequent route manipulation. This
can be fixed by deploying BGPsec {{-bgpsec}}.

The problem solved by this extension is that the best path selection defined in
{{Section 9.1.2.2 of -bgp}} simply counts how many AS numbers are in the
AS_SEQUENCE segments of the AS_PATH attribute, which is an integer. Therefore,
when an UPDATE is being sent to an external neighbor, the speaker may only
prepend itself once, or multiple times, which is basically equivalent to more
whole autonomous systems being on the way.

The BGPsec_PATH attribute {{Section 3 of -bgpsec}} already has a one-byte field
pCount which holds the number of ASN present. This document defines an
extension allowing a finer resolution of the pCount value.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

# Update to the BGPsec_PATH Attribute

This document defines a flag, called "Fractional pCount". When this flag
is set in the Secure_Path segment of the BGPsec_PATH attribute, the pCount
consists of three bits of an exponent and five bits of a mantissa.

    +----------+
    | EEEMMMMM |
    +----------+

The value of the pCount is then:

    1 + (M-1) * 2^(E-2)

This formula may produce values lesser than one. The implementation MUST
correctly implement these cases. It is NOT RECOMMENDED to set these values.
It is also NOT RECOMMENDED to use the Fractional pCount representation for
integer values of pCount.

For the purposes of best path selection, the sum of all pCount values in the
BGPsec_PATH attribute shall be used in the comparison instead of the length of
the reconstructed AS_PATH, i.e. in the words of {{Section 9.1.2.2 of -bgp}},
remove from consideration all routes that are not tied for having the smallest
value of TotalCount which is either the number of AS numbers present in their
AS_PATH attributes, where AS_SET counts as one, or the sum of all pCount values
in their BGPsec_PATH attributes.

Subsequently, in the validation algorithm in {{Section 5.2 of -bgpsec}},
the step 7 is updated: If the UPDATE message was received from a peer that
is not expected to set pCount<1, then check to ensure that the pCount field
in the most recently added Secure_Path Segment is at least 1.

## Backwards compatibility

Whenever the Fractional pCount flag is not known by the BGP speaker,
the received pCount is interpreted as an integer. The bit format is therefore
deliberately constructed so that Fractional pCount values reinterpreted
as an integer between 1 to 31 have adequate values:

| Integer | Fractional |
|---------|------------|
|       1 |          1 |
|       2 |  1 +   1/4 |
|       3 |  1 +   2/4 |
|     ... |        ... |
|      30 |  8 +   1/4 |
|      31 |  8 +   2/4 |

If there are multiple possible representations of the same value, the
implementations SHOULD use that one with the lowest possible exponent.

## Reconstructing the AS_PATH attribute

It is not possible to reconstruct the AS_PATH attribute exactly when using
fractional pCount. It is possible, though, to reconstruct the attribute
approximately.

1. TotalCount value is calculated as the sum of pCount values of
   all Secure_Path Segments.
2. All Secure_Path Segments with pCount < 1 are removed.
3. All remaining pCount values are rounded down to the nearest integer value.
4. The process described in {{Section 4.4 of -bgpsec}} is used.
5. The first AS Number in the AS_PATH is repeatedly prepended to the AS_PATH,
   until the length of the AS_PATH is at least TotalCount.

This approach keeps all the AS Numbers in the path which would have otherwise
been in the path, and all the rounded-down fractional parts are fixed by the
repeated prepends.

# Deployment Considerations {#operational}

Whenever any BGP speaker sets a pCount value lesser than one, this value MUST
be expected to not appear in the reconstructed AS_PATH. Therefore, it will not
participate in AS Path Validation {{-aspa}} and Route Origin Validation {{-roa}}.
Appropriate precaution must be taken in such cases when publishing data into
the RPKI.

# Security Considerations {#security}

There are none, the BGPsec principles stay the same.

# IANA Considerations {#iana}

IANA is hereby requested to assign a flag for the "Fractional pCount"
in the registry of [BGPsec_Path Flags](https://www.iana.org/assignments/rpki#bgpsec-path-flags).


--- back

# Acknowledgments
{:numbered="false"}

TODO acknowledge.
