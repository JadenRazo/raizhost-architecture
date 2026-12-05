# Current state and evidence

[System overview](../README.md) · [Design decisions](decisions.md)

## Account defaults, client-path alarms and a state restore drill — December 5, 2026

Three additive changes were applied to the primary account on December 5, each
from a saved Terraform plan that an independent review had read first. Nothing
was replaced or deleted, and no site, function, API or database was changed.

| Change | Applied | Verified by |
| :-- | :-- | :-- |
| Account defaults: public sharing of disk snapshots blocked in the primary region; new instances default to token-required instance metadata; an IAM password policy with no expiry; rejected-traffic flow logs for the production network; the queryable copy of management events kept 90 days instead of 14 | 7 added, 1 changed, 0 destroyed | Each setting read back from the API; both running instances unchanged; flow-log delivery status and real records observed; a no-change plan afterwards |
| Alarms on the path a paying customer's request takes: 5xx at each client-facing HTTP API, execution errors on each client-facing function, and sustained account Lambda saturation | 7 added, 0 changed, 0 destroyed | Alarm names shown to be unused beforehand; each alarm's metric series shown to have data; all seven reached OK; earlier alarms unchanged; a no-change plan afterwards |
| Cost allocation: five more tag keys activated beside the existing one, and a written tagging standard | 6 added, 0 changed, 0 destroyed | Active key list read back; budgets unchanged; a no-change plan afterwards |

Two findings from the measurements matter more than the changes:

- **The shared Lambda limit is refusing requests.** The account allows ten
  concurrent executions across every function. Over the 14 days to December 5
  that limit was reached on ten days, and one client-facing API returned 5xx to
  24 requests in three five-minute windows. The new alarms make each such window
  visible and name the affected path. They do not prevent it.
- **The limit was not raised in this batch.** A higher limit lets a request
  flood run more functions at once, and at the time no API had a request
  ceiling. The quota request is prepared and paired with a ceiling on each
  live API as the next change. An earlier draft of this record said the limit
  was the only bound on database connections; that was wrong. The functions
  reach the database through a connection pooler that bounds server
  connections per database, which was confirmed from the running system.

What review changed before anything was applied: the first draft of the account
defaults set a metadata hop limit that would have loosened, not tightened, the
boundary for instances that do not set their own; and the first 5xx alarm rule,
backtested against the same 14 days, would have fired for none of the three
real incidents. Both were corrected and re-reviewed.

Separately, the lab's Terraform state was damaged on purpose twice (once made
unreadable, once emptied) and restored both times by copying an earlier object
version forward. Each restore was byte-identical to the baseline and was
followed by a no-change plan. The procedure and its limits are in
[the lab's pull request 2](https://github.com/JadenRazo/eks-compute-operations-lab/pull/2).
The drill covered one small state and did not exercise the production state
bucket.

Limits of this record:

- Flow logs cover one of three networks and record refused traffic only.
- The password policy does not govern the root user or single sign-on users.
- The new alarms are silent when they clear, and no notification from them has
  been tested by injecting a failure.
- Tag activation attributes nothing retroactively and tags no resource. About
  64% of November usage carried no value for the primary cost tag.
- One infrastructure stack's deployed state was found to be ahead of its main
  branch: two alarms applied in November from a pull request that is still
  open. The December alarms are stacked on that branch until it merges.

Private resource identities, plans, review verdicts and command output remain
in the infrastructure repository's evidence record.

## Database storage move — November 14, 2026

The anchor's PostgreSQL data now lives on the host's dedicated data volume
instead of its root disk. One maintenance window on November 14 moved it. The
database was unavailable for about three and a half minutes, no rollback was
needed and no acknowledged write was lost.
Private resource identities, script revisions, review verdicts and receipts
remain in the operations record
([operations PR 15](https://github.com/JadenRazo/raizhost-operations/pull/15)).
No reboot, routing change, capacity increase or Lambda change was part of the move.

| Observation in UTC | Result and limit |
| :-- | :-- |
| Isolated rehearsals before the window | A restore of the latest real backups, a forward and a reverse copy with a surviving post-cutover write, and a container-runtime restart with the device absent all passed on disposable resources using the final scripts. Rehearsal hardware differs from the anchor; copy timing on the anchor was measured separately during the online seed. |
| Root protection snapshot completed at 20:09 | Taken before any change to the anchor. It protects the pre-move root; restoring from it was not exercised. |
| Online seed, 20:25–20:30 | The blank volume was formatted once and seeded while the database kept serving from root. No interruption. |
| Maintenance window, 20:39:05–20:42:53 | Scheduled jobs and application deployments were paused and then restored to their recorded states. Database serving resumed at 20:42:37. The portal health endpoint returned 502 from 20:39:17 to 20:42:29; a probed client site and the LLM Tracker health endpoint stayed available. |
| Copy verification inside the window | After a clean shutdown, a final delta copy and a full checksum comparison of both trees found no difference, and control data matched. PostgreSQL then started on the new volume without recovery. Database list, roles, extensions and per-database sizes were identical before and after. |
| Checks at 20:43–20:49 | Collectors that need both private egress and the database ran with zero errors. Database and pooler logs since the restart held no warnings. Three alarms fired because of the window and every alarm then returned to OK. Unrelated services on both hosts kept their start times. |
| Data-disk signal corrected at 21:08 | The data-disk measurement had read the root filesystem. It now reads the database volume, about 22% used, under the same alarm. Root usage is reported separately, about 60%. |

The database container now starts only when the expected filesystem is mounted.
Its storage is bound to the filesystem identity instead of a host path, a start
guard refuses any other storage, and the former path is fenced so a stale
configuration fails instead of creating an empty database on root.
The copy of the old data directory kept on root is stale from the moment of
cutover and is not a rollback target. Returning to root would need a
write-preserving reverse copy and a new interruption.

Journals are size- and age-bounded on both hosts, and the database and pooler
containers have bounded logs. A November 14 spike of root usage to 98% was traced
to temporary-file spill from one retired workload's query. That workload's
function is stopped and its database has a temporary-file cap. The cause of the
earlier 96.5% peak recorded below remains unproven.

Still unverified at the time of writing: the first non-empty scheduled snapshot of
the data volume and the first nightly logical backup after the move.
Infrastructure source does not yet describe the new mount, start guard or
container configuration; that must be reconciled before the anchor is rebuilt
from source. The move adds no failover: both hosts remain in one Availability
Zone and the anchor still carries the portal, database, cache and private egress
together. Estimated added recurring cost is about **$4 per month**, with a
planning maximum under $6, mostly the larger operations volume and data-volume
snapshots; posted charges are not yet established.

[Cloud operations](cloud-operations.md#what-runs-today) describes the resulting
layout and recovery boundaries.

## Operational repairs — November 1, 2026

New task-specific authorization covered the portfolio repairs excluded from the
October batch. Scoped production changes restored Redis authorization, replaced
the daily-summary executable and event contract, and added outcome monitoring.
Work and verification continued overnight into November 2.
Private source revisions, artifact hashes, request identities and rollback
receipts remain in the operations incident record. No legacy-root infrastructure
apply, capacity increase, historical bulk backfill or unrelated service restart ran.

| Observation in UTC | Result and limit |
| :-- | :-- |
| Redis recovery at 22:16; independent checks at 22:18 | The intended API user authenticates with its existing credential; permissions and other users were preserved. The same Redis image was recreated with an ACL file on its persistent mount. Isolated two-generation recreation tests also passed. |
| Portfolio API reads November 1 at 22:19/22:53 and November 2 at 00:07 | All three returned healthy with the database connected; delivered metadata correlated the later reads to successful cold-started handlers. This validates the repaired initialization path, not every historical business operation. |
| Summary replacement deployed at 22:19; bounded invocation at 22:20 | The October 31 summary committed once and independently matched source counts/maps. Serialization, read errors, empty days, atomic upsert and intended-date handling have regression coverage. The old dirty build source was incomplete; this is a deliberately reconstructed daily-only replacement. |
| Natural summary, November 2 at 00:05:25 | The November 1 report committed on the repaired source. An independent 00:07 database read verified exactly one row and matching counts, average and all four maps. This was an empty day; populated days and delayed/duplicate delivery were tested locally. |
| Lambda metrics, November 1 22:18–November 2 00:09 exclusive | API: three invocations, zero errors/throttles. Summary: two invocations, zero errors/throttles. Quiet intervals alone are not recovery evidence. |
| Independent summary monitor through November 2 00:09 | All 103 available one-minute samples confirmed the expected committed date. The existing host timer checks the database independently of the job; missing samples breach the new alarm. |
| API diagnostic logging enabled at 22:52 | Seven-day metadata-only records were delivered for both portfolio and tracker; request and integration IDs correlate handler outcomes. Routes remain the existing default route, so these records do not reconstruct application paths. |
| Budget routing changed at 22:52 | Both native email recipients remain on all five notifications. Their duplicate SNS delivery path was removed; thresholds, the gross budget and operational SNS routing remain unchanged. Future genuine notification delivery is pending. |
| Tracker routing deployed November 1 at 23:16; reads at 23:21 | Unknown and dotted paths returned real 404 documents with the intended cache policy; a known article and DB-backed health still worked. From 23:18–November 2 00:09, 1,683 accepted executions had zero errors/throttles and maximum concurrency seven. This does not validate comparable-burst recovery; no quota changed. |
| Tracker ingestion, November 2 at 00:05–00:09 | The corrected bounded fetch committed ten new link-only releases and its page validators. Final health reported database up and all 29 sources current without failures. |
| Portal workflow deployment, November 1 at 23:57 | All four jobs ran Node 22 before passing workflow guards. Public health returned the merged release and database up; Redis, PostgreSQL and PgBouncer containers were unchanged. |

The next natural summary window is **November 3, 00:05–00:10 UTC**, reporting
November 2. That future run is unobserved; November 2's run is verified above.
The overdue monitor changes
its expected date at 00:20, allowing the normal schedule, execution time and
execution retries; three failing one-minute samples then alert, subject to
ingestion delay. Prolonged delivery delays remain visible as overdue work.

The tracker throttle bursts reached the regional concurrency quota. October 29
origin 5xx counts aligned with throttled attempts, supporting a relationship to
the CloudFront incident. Historical callers remain unknown. The routing repair in
[PR 18](https://github.com/JadenRazo/llm-tracker/pull/18) removes reproduced
static-fallback errors and soft 404s. Newer accepted provider/parser work was
preserved; the existing frontier gate passed before deployment. A separate
Codex release-ingestion failure exceeded the response body cap. Its bounded
pagination repair in [PR 19](https://github.com/JadenRazo/llm-tracker/pull/19)
preserves the twenty-release scope, cap and committed per-page validators;
its first production verification exposed an insufficient per-page deadline.
[PR 20](https://github.com/JadenRazo/llm-tracker/pull/20) replaced that with one
shared twenty-second HTTP budget, retaining four pages and zero HTTP retries.
The final deployed source committed successfully. The failed intermediate run
made no partial writes. No accepted state or infrastructure capacity limit was
changed to pass a gate. The post-routing maximum request duration was about
9.92 seconds; lower concurrency and absent throttles do not prove every request
is fast or establish recovery under the historical burst.

Root and data-disk signals still monitor the same root filesystem. The attached
data volume is unmounted; no data migration or cleanup ran. Current usage was
about 62.4%; the cause of the earlier 96.5% peak and subsequent reduction remains
unproven. October privileged-IAM events matched documented disposable lab runs.
The portal's Node setup correction passed local Node 22 checks, protected CI and
deployment. A main-branch unit run
hit two focus assertions in unchanged UI tests; one failed-build-only rerun passed.
That intermittent test cause remains unresolved. Actual task-related CodeBuild
runtimes imply about **$0.39 compute**, before small log/artifact storage, within
the existing allowance; posted incremental charges are not established.
Portfolio and infrastructure source commits are preserved privately and remain
local/unmerged; their adoption must precede an unrelated rebuild of those paths.
Remaining IAM and independent-backup work from the
October batch is unchanged.

[Cloud operations](cloud-operations.md#portfolio-outcomes-and-request-diagnostics)
describes the new monitoring, cost allowance and recovery boundaries.

## Cloud-control reconciliation — October 11, 2026

The October 11 batch reconciled Terraform with live resources, added bounded
logging and alerts, extended backups, and retired unused portfolio messaging.
Earlier dated observations below retain their original scope.
[Cloud operations](cloud-operations.md) explains the current controls and limits.

Implementation merged after passing static CI: [infrastructure PR 15](https://github.com/JadenRazo/aws-infra/pull/15),
[portfolio retirement](https://github.com/JadenRazo/Project-Website/pull/80) and
[retirement merge](https://github.com/JadenRazo/Project-Website/pull/81).
The earlier accepted HTTPS origin is in
[infrastructure PR 12](https://github.com/JadenRazo/aws-infra/pull/12), with trusted
viewer-IP handling in [portal PR 108](https://github.com/JadenRazo/raizhost-app/pull/108).
Private repository links may require access. Detailed CLI, plan, review and restore
receipts remain in the operations cloud-controls audit; private resource and
release identifiers are not reproduced here.

| Verified observation | Scope and limit |
| :-- | :-- |
| Root normal Terraform plan at 15:53:35 UTC: exit 0, no actions, after reviewed state-only refresh and sensitivity metadata | State/configuration reconciliation verified; CI remains static only, no automatic apply |
| Read access to all three Cloudflare zones available | DNS records and state ownership unchanged |
| Portfolio messaging retirement deployed | Page/navigation, WebSocket origin/behavior, 8082 ingress and dedicated inline ECR policy removed; shared data and image archives retained |
| Existing multi-region CloudTrail adds 14-day CloudWatch logs and root-use, privileged-IAM and trail-change alerts | Existing S3 audit archive retained; no immutable or independent archive |
| ALB access logs enabled and delivered to private encrypted storage, seven-day retention | Actual delivery observed; production endpoint healthy |
| Host disk/memory/heartbeat telemetry, Lambda-error alarms, 11 operational and three security alarm actions enabled | SNS notifications added; existing EC2 reboot/recover actions preserved |
| Real telemetry-only pause entered ALARM in 210.6 seconds and returned to OK after resume | Applications untouched; separate CloudWatch-to-SNS action succeeded, human inbox receipt unconfirmed |
| Both broad budgets now use $250 gross; $10 CodeBuild filter corrected | Original CodeBuild dates and all settings/subscribers verified after protected CloudFormation update; notifications are not spending caps |
| October 1–10 gross usage $39.59; October forecast $129.86, read October 11 | Estimated billing signals, not the final monthly bill |
| Planning allowance $211.80 plus $25 reserve = $236.80 | Conservative allowance under the $250 ceiling, not measured spend or a hard cap |
| Operations root encrypted, 180 GiB; daily 08:00 UTC DLM retaining three installed | First scheduled snapshot expected October 12; snapshot restoration not demonstrated |
| Operations logical backup completed; exact-version archive passed two-database restore and config checks at 18:25 UTC | SQLite integrity, PostgreSQL restore/`pg_amcheck`, config identity and cleanup passed before enabling daily 10:30 UTC timer; AIOStreams/ZeroDay application startup not tested |
| Independent backup monitor extended to database, media and operations streams; all three healthy | All three alarms are OK with actions enabled; a fresh dedicated Terraform plan has no changes |
| Retention installed: operations current 30/noncurrent seven days; anchor database and actual media current 365, Glacier transition at 30, noncurrent 30 days | Permanent archive preserved; retention alone is not recovery |
| Legacy portal S3 uploads versioned; current objects indefinite/noncurrent 365 days | Actual portal media remains Docker-local and is archived separately |
| Real portal backup restore passed in 8m43s; cleanup finished in 8m46s | Ten connectable databases/extensions and empty media verified; login, draft save and local Git publication passed in isolated resources |
| Database and media receipts were 9h56m and 7h56m old at drill start | Observed recovery points, not guarantees; daily backups can lose roughly a day when successful |
| Both hosts remain in one AZ; anchor data remains on root, attached 60 GiB unused | No host, AZ or regional failover added |

### Remaining scope

First scheduled operations-root snapshot and human notification inbox receipt
remain unverified. The restore tests do not establish customer-site deployment,
PITR, disabled retained-database recovery, snapshot restoration or infrastructure
failover. The October 8 **7m11s database-only restore** below remains historical
evidence; it is distinct from the October 11 application rehearsal.

The October batch selected recommendations 4–8. Operations AdministratorAccess removal,
portfolio Lambda repairs and independently protected backups (1–3) were excluded
from that batch. The November 1 section records newly authorized portfolio repairs;
IAM and independently protected backups remain unresolved. IAM Access Analyzer findings remain open. Scoped backup
permissions do not reduce an attached administrator policy.

## Backup-monitoring follow-up — October 9, 2026

The second accepted increment adds independent backup monitoring. This section
updates that control and the budget; the October 8 and September records below
retain their original scope and dates. Serving and deployment diagrams still
describe the same application paths.

| Observation | What it establishes |
| :-- | :-- |
| Deployed monitor code matches the reviewed package; both database/media checks healthy | Completion receipts and archive metadata are consistent and fresh at the read, not proof of newly restored data |
| Two actual EventBridge invocations observed; both health alarms OK with actions enabled | The installed 15-minute schedule reports outside the anchor/VPC and is connected to the existing operator topic |
| Separate alarm exercised missing, healthy and explicit-failure data with no actions, then was removed | Failure/recovery and missing-reporting detection were observed without synthetic notifications or backup changes |
| Dedicated monitoring Terraform state returns no changes | Deployed resources and source agree; legacy root remains held |
| Gross budget forecast $124.34; estimated month-to-date $29.10 | October 9 read of budget data updated October 8 at 23:40 UTC; the $250 ceiling and $25 design reserve remain |
| Portal health at 01:08 UTC reports database up and the recorded private release revision | The previously accepted release remains healthy; no app release occurred in this increment |
| HTTPS origin/client-identity and machine-IAM changes have passing preparation checks and CI, but no independent review verdict | Prepared only: current HTTP origin and operations AdministratorAccess remain, with explicit follow-up ownership |

[Cloud operations](cloud-operations.md) records the monitoring path, $3/month
allowance, shared-concurrency limit, recovery boundaries and source PRs. No new
application, AZ or regional failover capability is claimed.

## Cloud follow-up — October 8, 2026

AWS CLI and bounded host/SQL inspection established the baseline, followed by
reviewed, authorized infrastructure changes. [Cloud operations](cloud-operations.md) is the current authority
for the facts in this table; the September application and release evidence below
remains a dated record, not a new check of every application workflow.

| Observation | What it establishes |
| :-- | :-- |
| September gross AWS cost excluding credits/refunds: $127.32 | A measured monthly baseline, not the credit-adjusted bill or a per-client allocation |
| October forecast $120.78 and estimated month-to-date $25.22 | Point-in-time budget/billing signals; not the completed October bill |
| Anchor and operations host share one Availability Zone | Current EC2 topology does not provide AZ failover |
| Operations host still carries production dependencies | Scheduling it off is not yet an accepted cost saving |
| New backup scripts are installed; exact S3 versions passed checksum/content checks | Archive completion and media coverage verified; active media is empty |
| Ten connectable databases restored into isolated PostgreSQL 17.11 | Loading 6m04s; full rehearsal 7m11s; extension/index checks and editor integrity pass; no application failover claim |
| PostgreSQL 17.10; retained inactive data is outside logical-dump coverage | Migration and recovery must account for retained data separately |
| Owner portal runs the recorded private release revision | CI and Deploy passed; public/host health report exact SHA and DB up; Node 22.23.3, Next 15.5.27, Sharp 0.35.5 and native JPEG/WebP/AVIF checks verified |
| Isolated foundation stack: 11 additions applied, zero replacements/deletions; subsequent no-change plan | Code and live controls agree within this stack; legacy root remains held |
| CloudTrail delivered logs; 2/2 digests and 26/26 log files validated | Completed first-hour window, with private/versioned audit storage; not immutable or organization-wide logging |
| Regional EBS encryption default and external-access analysis enabled | Default protects new regional volumes; 12 initial non-public trust findings inspected and left active for review |
| Gross budget $250; 80/90/100% actual and 90% forecast alerts | Preserved recipients and Credit/Refund exclusions; notifications do not enforce a hard cap |
| CRM and quotes tables deletion-protected, 35-day PITR retained | Live protection and owning bootstrap sources reconciled; item deletion and restores remain separate concerns |

Foundation, backup and table-source changes passed independent review and relevant
tests. The live database was not a restoration target: the drill used an isolated,
disposable copy, which was removed after verification. Application image-processing
patches and a pinned ECR Public build image passed deployment and final live checks.
DNS, serving topology and production database placement were not
changed. Future failover work follows the gates in the cloud-operations guide.

The final application CI and Deploy runs completed successfully; deployment finished at 20:59:15 UTC. Public health was
checked at 21:44 UTC, followed by host/native-library and backup-preservation checks.
Detailed workflow identifiers remain in the private operations record. The earlier Docker Hub
rate-limit failure stopped before image publication; the pinned ECR Public source
resolved it through a new tested release.

## September application audit

**Documentation check: 2026-09-12 UTC.** This is a scoped record for RaizHost's website,
owner portal, tracker, and client delivery. Recheck the affected rows after a release or
topology change; review this snapshot by **2026-10-12**.

Source describes implementation, a successful workflow records a release, live GitHub
settings establish configured gates, and a live response reports what an endpoint observed
at a particular time. None alone is a full AWS inventory or a recovery test.

## Application revisions inspected

| Repository | Selected revision | Source used |
| :-- | :-- | :-- |
| `JadenRazo/raizhost` | Recorded in private source evidence | Production workflow; quote/CRM clients and function code |
| `JadenRazo/raizhost-app` | Recorded in private source evidence | Content contract and source adapter; draft/publish services; auth; anchor/CI/deploy files |
| [JadenRazo/llm-tracker](https://github.com/JadenRazo/llm-tracker/tree/457f1f14544f4de3ebdfa6115a3b8537b37baea2) | `457f1f14544f4de3ebdfa6115a3b8537b37baea2` | Registry, pollers, schema, page/cache configuration, health and deploy workflow |
| `JadenRazo/aws-infra` | Recorded in private source evidence | Tracker edge/VPC declarations, shared networking, Terraform CI hold |
| `JadenRazo/showersautodetail` | Recorded in private source evidence | Client Deploy workflow, package commands, content import, preview base and indexing |

Tracker source is public. Other evidence includes private repositories; this page publishes
the relevant behavior and public tracker revision without exposing private release metadata, resource identifiers or credentials.

## GitHub gate settings

Read on **2026-09-12 UTC** through the authenticated GitHub REST API:

| Read | Result used in the diagrams and guides |
| :-- | :-- |
| `repos/JadenRazo/{repo}/branches/main/protection` for marketing, portal, tracker and infrastructure | Portal requires `build` and `e2e`; tracker requires `Typecheck, lint, build`; both require an up-to-date branch. Marketing and infrastructure have no required status checks configured |
| Approving-review count in those protections | 0 for all four; conversation resolution and administrator enforcement enabled |
| `repos/JadenRazo/{repo}/rules/branches/main` | Empty for all four: no additional active ruleset rules returned |
| `repos/JadenRazo/raizhost/environments/production` | No protection rules; no deployment branch policy |

These settings can change independently of a commit. Recheck them when modifying release
gates. [CI/CD](ci-cd.md) explains the consequences; [authorization](authorization.md)
separates configured checks from operator approval. Workflow source establishes that the
portal and tracker deploy jobs do not declare an environment gate. No GitHub protection
setting or application workflow was changed for this documentation expansion.

## Deployment and live observations

| Surface | Evidence observed | What it establishes |
| :-- | :-- | :-- |
| Marketing | Recorded private deploy run, success on 2026-09-06, matching the selected SHA; public homepage fetched on 2026-09-12 | Recorded release and reachable public content; no live build-SHA endpoint was used |
| Owner portal | Recorded private deploy run, success on 2026-09-05; health at 2026-09-12 04:06 UTC reported `ok: true`, `db: up`, and the selected SHA | Exact app revision and database reachability at that check |
| Tracker | [Deploy run 34652750204](https://github.com/JadenRazo/llm-tracker/actions/runs/34652750204), success on 2026-09-11, matching the selected SHA | Recorded deployment of the web image and tier bundles |
| Tracker health | At 2026-09-12 04:06 UTC: `ok: true`, `db: up`, 26 sources, no failing or never-run sources; last poll at 04:02:45 UTC | Reported ingestion health at that moment; not an independent per-source cadence audit |

Health evidence came from read-only GETs to [the portal health endpoint](https://app.raizhost.com/api/health)
and [the tracker health endpoint](https://llm.raizhost.com/api/health). These links now return
current responses, which may differ from the dated observations above. No manual poll,
customer content write, or application deployment was performed for this documentation change.

## Owner publication evidence

The [owner walkthrough](owner-publishing.md), [client CI/CD](client-site-cicd.md), and
[status guide](publish-status.md) were traced through portal source and Showers' client
workflow, rather than inferred from the portal's own code-release pipeline.

| Observation | What it establishes |
| :-- | :-- |
| Recorded preview content commit and successful workflow, 2026-09-05 | A content-only push to `preview` completed all workflow steps, including S3 sync, invalidation request and HTTP smoke |
| Recorded live content commit and successful workflow, 2026-09-05 | A separate content-only push to `main` completed the same workflow's live target |
| Both commits modified only `raizhost/content.json` and share the recorded parent revision | The observed live update was a separate commit, not a merge of the preview commit |
| Showers branch protections read 2026-09-12: main has a PR policy, 0 required approvals, no required status checks and `enforce_admins: false`; preview returns “Branch not protected”. Branch-rules API returns `[]` for both | Direct publication still depends on the source credential's permitted write/bypass scope. This read does not prove that any GitHub App installation can push main |
| Anonymous GETs at approximately 2026-09-12 07:44 UTC: [public root](https://showersautodetail.com/) and [preview root](https://showersautodetail.com/_preview/) both returned 200 | Public output was reachable without a portal session. Preview HTML had `noindex, nofollow`, a production canonical and preview-prefixed URLs; the public root had an indexing directive |

The observed workflow titles identify admin-created content updates. They do not establish
a fresh non-admin owner journey or completed customer onboarding. This documentation audit
did not press Preview/Publish, upload a file, read tenant credentials or change content.
It also did not assert that the served HTML matches every field in either commit. Source
links may require repository access; private resource identifiers remain omitted.

Branch-policy evidence came from `repos/JadenRazo/showersautodetail/branches/{branch}/protection`
and `repos/JadenRazo/showersautodetail/rules/branches/{branch}` for main and preview. No policy
was changed. GitHub documents [PR requirements and administrator exemptions](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches);
a required approval count of zero is not proof of unrestricted direct writes.

Two implementation limits are material: Showers' post-deploy check is an HTTP HEAD request,
not an assertion of the changed page body; and uploads create separate live-branch commits
eligible for its push workflow. The latter is inferred from the adapter and trigger, not
from a newly performed photo upload. These distinctions are explicit in the walkthrough.

## Infrastructure and operations evidence

The operations AWS map contains a mixture of older full inventory reads and later
application-specific corrections. Its latest heading date is not a fresh inventory. In that September
session, the AWS CLI had no active credentials, so a live distribution/routing inventory
could not be completed. Infrastructure diagrams therefore reflect inspected application
source, infrastructure declarations, and recorded corrections; they are not a claim that
every AWS property was freshly read.

The code and records support these paths:

- Static websites use CloudFront and private S3 origins.
- The owner portal runs in Docker on the anchor; its earlier Lambda path was retired.
- Tracker pages use API Gateway/web Lambda, with a separate S3 static-bundle path.
- Scheduled tracker pollers write to Postgres through PgBouncer on the anchor.
- Quote and CRM browser requests call their separate API Gateways and DynamoDB-backed functions.
- Client owner publication commits source; the client repository's workflow publishes files.

Operations use Codex for implementation and fresh Astra medium contexts for independent
review. Applicable runtime permissions and explicit effect authorization govern production
actions. A legacy hook file is not proof that a hook executed in a Codex session.

## Open verification work

| Item | Owning evidence to obtain | Documentation consequence |
| :-- | :-- | :-- |
| Broader routing and account inventory | Extend the October scoped AWS inspection to other-region, learning-account and client details as needed | October host/topology facts above have a stated scope; no universal fleet or schedule guarantee |
| Ongoing cost | Recheck whole-account gross billing after the new controls and CI usage appear | September usage and October forecast above are dated observations; validate the later steady-state target before migration |
| Infrastructure maintenance | Review future live changes against a fresh plan and the owning state | October 11 root reconciliation and budget date/subscriber verification are complete; CI remains static only |
| Live deployment trust and grants | Read deployed IAM trust/resource policies and CodeConnections installation scope against the inspected OIDC/runner declarations | The identity diagram describes the mechanism and source configuration, not a fresh least-privilege audit |
| Remaining recovery work | Observe the first operations DLM snapshot; prove snapshot/PITR, retained disabled-data and host/AZ/region recovery separately | October 11 portal application and operations database/configuration restores passed within their stated scope |
| Portal GitHub credential migration and owner onboarding | Runtime configuration and completed handoff evidence | Adapter capability is documented without declaring rollout complete |
| Client hosting details beyond the Showers example | Each site's source workflow, resource registry, tenant mapping and live preview/public checks | The concrete Showers pipeline is documented; no universal cache, rollback, preview-access or completed-onboarding guarantee |

Use the [application guides](../README.md#follow-a-path) for behavior, and this page for
verification scope. Avoid copying changing inventory or billing numbers into every diagram.
