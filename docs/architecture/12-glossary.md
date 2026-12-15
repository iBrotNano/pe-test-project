# 12. Glossary

This glossary defines domain language. It intentionally excludes code-level implementation terminology.

| Term | Definition |
|---|---|
| **Accepted Intake** | The normalized, validated business input retained for an Assessment Request and used exactly once as the source of its initial routing decision. |
| **Assessment Request** | A tenant-owned record representing a submitted damage-assessment order, including accepted input and immutable initial routing outcome. |
| **Automatic Review** | The route selected when a non-expert request contains a damage photo and at least one invoice or cost estimate. |
| **Awaiting Documents** | The initial status of a Manual Review request whose required document groups are incomplete. |
| **Configuration Owner** | An administrative principal authorized to manage routing configuration but not to read corporation Assessment Requests. |
| **Configuration Revision** | One atomically committed version of country and corporation routing settings. |
| **Corporation** | The canonical tenant and owner of Assessment Requests. “Insurer” is a descriptive synonym in stakeholder language, not a separate domain concept. |
| **Corporation Caller** | A caller authenticated as a corporation that submits and retrieves that corporation's Assessment Requests. |
| **Corporation Credential** | The presented secret used to authenticate a corporation. It is distinct from a credential digest and from the configuration-owner credential. |
| **Credential Digest** | The non-reversible stored value used to recognize a presented credential; it is not returned as a resource. |
| **Damage Type** | The case-sensitive classification: `Water`, `Fire`, `Storm`, `Glass`, or `Other`. |
| **Expert Review** | The route selected by an emergency, threshold, or always-expert damage-type rule. |
| **External Order Identifier** | The caller's case-sensitive business reference, trimmed before validation and retention. This slice makes no uniqueness or repeat-submission guarantee. |
| **Incident Date** | The ISO calendar date of the incident, evaluated against the UTC current date and a three-calendar-year inclusive lower boundary. |
| **Manual Review** | The fallback route when no earlier expert or automatic rule matches. |
| **Missing Document Groups** | Ordered unmet requirements for Manual Review: `DamagePhoto`, followed when applicable by `InvoiceOrCostEstimate`. |
| **Open** | The initial status of an Expert Review or Automatic Review Assessment Request. |
| **Route** | The initial review destination: `ExpertReview`, `AutomaticReview`, or `ManualReview`. |
| **Routing Configuration** | Country currency and threshold plus corporation threshold overrides, always-expert damage types, and notification destinations. |
| **Routing Decision** | The route, stable deciding reason, resulting initial status, and missing-document groups for accepted input at a committed configuration revision. |
| **Routing Reason** | Stable explanation of the first matching routing rule: `Emergency`, `ThresholdReached`, `AlwaysExpertDamageType`, `CompleteDocuments`, or `ManualReviewDocumentsRequired`. |
| **Tenant** | The security boundary represented by a Corporation. Tenant data is visible only to authenticated authority for that Corporation. |
| **Threshold** | The applicable expert-review amount: the corporation's country override when present, otherwise the country's default. Equality selects Expert Review. |
| **Version** | The current opaque representation identity of an Assessment Request, exposed as an ETag. It is distinct from a configuration revision. |
