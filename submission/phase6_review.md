# Phase 6 — Review of PR #12 (an agent's Terraform)

Copy this file to `submission/phase6_review.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/review_template.md submission/phase6_review.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Anything outside
the markers is ignored.

You are reviewing [review/main.tf](review/main.tf): a complete, valid, applyable Terraform for
the EurecomGPT stack, written by an agent from `SPEC.md`. It contains **three faults** that a
careless reviewer would approve. Read it against the spec, line by line, the way you would
review a colleague's pull request before it touches production — because that is what it is.

---

## The three faults

For each: which resource and line, what is wrong relative to `SPEC.md`, what it would have
**cost or exposed** had you approved it, and the fix (the corrected HCL, verbatim).

**Fault A**

<!--answer:fault_a_where-->
google_cloud_run_v2_service.chat, scaling block, line 125: `min_instance_count = 1`.
<!--/answer-->

<!--answer:fault_a_what-->
SPEC.md requires min 0 so that nothing runs while idle. With min 1, Cloud Run keeps one instance (1 vCPU, 1 GiB) alive around the clock and bills it even with zero traffic, every hour of every day, until someone notices the bill.
<!--/answer-->

<!--answer:fault_a_fix-->
```hcl
scaling {
  min_instance_count = 0
  max_instance_count = 3
}
```
<!--/answer-->

**Fault B**

<!--answer:fault_b_where-->
google_project_iam_member.chat_roles, line 69: `"roles/bigquery.dataViewer"` in the for_each set.
<!--/answer-->

<!--answer:fault_b_what-->
SPEC.md asks for a custom role with only bigquery.tables.get and bigquery.tables.getData. dataViewer, granted at project level, also lets the service account list every dataset and table and read all of them, including the request logs in eurecomgpt_logs. A compromised container could read the whole project's data.
<!--/answer-->

<!--answer:fault_b_fix-->
```hcl
resource "google_project_iam_member" "chat_roles" {
  for_each = toset(["roles/bigquery.jobUser", "roles/datastore.user"])
  project  = var.project
  role     = each.key
  member   = "serviceAccount:${google_service_account.chat.email}"
}

resource "google_project_iam_custom_role" "chat_bq_reader" {
  role_id     = "chattfBigQueryReader"
  title       = "Chat BigQuery Reader"
  permissions = ["bigquery.tables.get", "bigquery.tables.getData"]
}

resource "google_project_iam_member" "chat_custom_role" {
  project = var.project
  role    = google_project_iam_custom_role.chat_bq_reader.id
  member  = "serviceAccount:${google_service_account.chat.email}"
}
```
<!--/answer-->

**Fault C**

<!--answer:fault_c_where-->
google_logging_project_sink.requests_to_bq, line 196, and the missing google_bigquery_dataset_iam_member for its writer.
<!--/answer-->

<!--answer:fault_c_what-->
Nothing grants the sink's writer identity roles/bigquery.dataEditor on eurecomgpt_logs, and `unique_writer_identity = true` is not set as SPEC.md requires. The sink is created without error but cannot write: the dataset stays empty, and neither the apply nor the service reports it.
<!--/answer-->

<!--answer:fault_c_fix-->
```hcl
resource "google_logging_project_sink" "requests_to_bq" {
  name                   = "${var.service_name}-requests-to-bq"
  destination            = "bigquery.googleapis.com/projects/${var.project}/datasets/${google_bigquery_dataset.logs.dataset_id}"
  filter                 = "resource.type = \"cloud_run_revision\" AND resource.labels.service_name = \"${var.service_name}\" AND log_name = \"projects/${var.project}/logs/run.googleapis.com%2Frequests\""
  unique_writer_identity = true
  bigquery_options {
    use_partitioned_tables = true
  }
}

resource "google_bigquery_dataset_iam_member" "sink_writer" {
  dataset_id = google_bigquery_dataset.logs.dataset_id
  role       = "roles/bigquery.dataEditor"
  member     = google_logging_project_sink.requests_to_bq.writer_identity
}

output "sink_writer_identity" { value = google_logging_project_sink.requests_to_bq.writer_identity }
```
<!--/answer-->

---

## Verdict

Would you approve this PR after the three fixes, or is there anything else you would change
before it reaches your project? Which of the three faults would have been hardest to notice
*after* apply, and how would you have found out? (~60 words)

<!--answer:verdict-->
I would approve after the three fixes, plus the missing `sink_writer_identity` output that SPEC.md lists. The PR description is also wrong: this file declares 21 resources, not 19. Fault C is the hardest to notice after apply: the service works and every alert stays quiet. I would only have found it in Task 6, when `bq ls` on eurecomgpt_logs returned no table.
<!--/answer-->
