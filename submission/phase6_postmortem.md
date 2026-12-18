# Phase 6 — Capstone Post-mortem

Copy this file to `submission/phase6_postmortem.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/postmortem_template.md submission/phase6_postmortem.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or screenshots freely.

Numbers in section 1 must **match `submission/phase6_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only.

| | Value |
|---|---|
| Resources Terraform created (`terraform.resource_count`) | <!--answer:tf_resource_count-->23<!--/answer--> |
| Load test: requests sent (`loadtest.requests`) | <!--answer:load_requests-->149<!--/answer--> |
| Load test: p50 latency, ms (`loadtest.latency_ms.p50`) | <!--answer:load_p50_ms-->192.6<!--/answer--> |
| Load test: p99 latency, ms (`loadtest.latency_ms.p99`) | <!--answer:load_p99_ms-->117192.3<!--/answer--> |
| Peak Cloud Run instances during the test (`loadtest.max_instances`) | <!--answer:load_max_instances-->3<!--/answer--> |
| Resources left in state after destroy (`destroyed.resources_remaining`) | <!--answer:tf_remaining-->TODO<!--/answer--> |

---

## 2. Infrastructure as code

**From zero, and back.** What did `terraform apply` create that you had built by hand across
Phases 4 and 5, and what did it *not* create (and why not)? After `terraform destroy`, what
still exists in your project, and why is that the right split? (~80 words)

<!--answer:iac_scope-->
Terraform rebuilt what I had set up by hand in Phases 4 and 5: the APIs, a service account just for the service (before, it ran as the default compute account, which has Editor), the custom BigQuery role and the bindings, the TF-IDF table loaded again from the Parquet, the Cloud Run service with its public access, and the alert policy, log metric and log sink. It didn't create the bucket and its files, the Firestore database or the chat:v2 image. Those are data and build outputs from earlier phases, so it only reads the bucket and doesn't touch the rest. After destroy they are still there, along with the APIs (disable_on_destroy = false). That's the right split: Terraform can rebuild everything it manages from code in minutes, but it can't rebuild the data.
<!--/answer-->

**Something broke.** Every capstone hits at least one apply or destroy error — a missing API, a
permission the sink needed, a name already taken, an ordering problem. Describe one you hit,
what the error said, how you diagnosed it, and what the fix was. (~70 words)

<!--answer:what_broke-->
terraform plan failed with "Error 403: agent-operator does not have storage.buckets.get access to the Google Cloud Storage bucket". The stack reads the bucket as a data source, and storage.objectViewer, the role from Task 1, reads the files but not the bucket itself. I gave agent-operator roles/storage.legacyBucketReader on that one bucket rather than a role on the whole project. Later, Terraform failed with "invalid token JSON from metadata: EOF", because the Cloud Shell metadata server had expired during a break. I recreated the Application Default Credentials. My first try was made while still impersonating, so Terraform impersonated the agent twice and got "iam.serviceAccounts.getAccessToken denied"; it worked once I redid it as myself.
<!--/answer-->

---

## 3. Elasticity, measured

**Explain the scale-out.** Using your numbers from section 1: why did Cloud Run reach the peak
instance count it did — which setting in `main.tf` decided that, and what would have happened
with Cloud Run's default concurrency of 80? Where does the p99 latency come from? (~90 words)

<!--answer:elasticity_explanation-->
Cloud Run went up to 3 instances because max_instance_count = 3 in main.tf. At 5 requests per instance (first run), 20 clients would need 4 instances, so the cap stopped it at 3. At 10 (this run) they need 2, and the slow /chat requests filled them. With the default of 80, one instance would have taken all 20 clients and the service would never have scaled out. The p99 of 117 s comes from /chat. One /chat alone took 43.6 s on a warm instance (NumPy on one vCPU, 200 tokens, no KV cache). Twenty of them on 3 CPUs need around 290 s of work, more than the 120 s of the test, hence 61 errors out of 149. The first run, at 5, gave 336 requests and 194 errors, mostly 429.
<!--/answer-->

**The log sink.** Paste the query you wrote yourself against the request-log table in BigQuery
— not the worked example from Task 6 — and one line of its result. (verbatim)

<!--answer:log_sink_query-->
```sql
SELECT REGEXP_EXTRACT(httpRequest.requestUrl, r'https?://[^/]+(/[^/?]*)') AS path,
       COUNT(*) AS n,
       ROUND(AVG(httpRequest.latency), 3) AS avg_s,
       ROUND(APPROX_QUANTILES(httpRequest.latency, 100)[OFFSET(99)], 3) AS p99_s
FROM `eurecomgpt-511211.eurecomgpt_logs.run_googleapis_com_requests`
GROUP BY path ORDER BY n DESC
```

```
| /chat | 95 | 102.968 | 299.972 |
```

httpRequest.latency arrived as FLOAT64 in my table, not as a "0.153s" string, so REPLACE failed and I aggregated the column directly.
<!--/answer-->

---

## 4. At 1,000× scale

**What breaks first.** If a thousand times more users arrived tomorrow, which component of the
stack you built — the Cloud Run service, Firestore, the BigQuery retrieval query, the model
download at startup, the single region — fails first, how would you know (which metric or alert),
and what is the first change you would make? (~100 words)

<!--answer:scale_1000x-->
The Cloud Run service breaks first, and it already does at 20 clients: one /chat takes 43.6 s of CPU, and the stack has 3 instances of 1 vCPU. With 1000 times more users, nearly every request would get a 429 or be cut off at the 300 s timeout with a 504. I would see it in run.googleapis.com/request_count by response code, in the p99 latency, and in instance_count stuck at the maximum. My 5xx alert would only catch the 500s and 504s, because 429 is a 4xx, so I'd fix that alert first. The first real change is cheaper inference (a KV cache, fewer generated tokens, or a GPU), then a higher max_instance_count. BigQuery would come next: every /chat runs a query, so the concurrency quota and the cost would follow.
<!--/answer-->
