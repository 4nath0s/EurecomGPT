# Phase 6 — Supervision Log

Copy this file to `submission/phase6_supervision.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/supervision_template.md submission/phase6_supervision.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Fill it *as you
go*, not from memory afterwards: the approvals table is a log, and its value is in what you
decided at the time.

---

## 1. Setup

**Which agent, and how you ran it** (tool and version; where `policy.json` was translated to):

<!--answer:agent_tool-->
I used Gemini CLI in Cloud Shell, run from the repo root in its default mode, where it asks before every shell command and every file edit. It was v0.73.0 when I started and updated itself to v0.74.1. My EURECOM account was refused for Gemini, so I signed in with a personal Google account. It ran on Gemini Pro until the free quota ran out, then on gemini-3-flash-preview. I put policy.json into .gemini/settings.json: GEMINI.md as the context file, and the forbidden commands in tools.exclude. The CLI warned me that tools.exclude is deprecated and will be replaced by its policy engine. I also used Claude as a chat assistant to help me read errors and decide what to approve.
<!--/answer-->

**The identity you gave it.** The roles you granted `agent-operator` and the one role you
deliberately withheld — and why that one. (~50 words)

<!--answer:agent_identity-->
The agent ran as agent-operator, which I impersonated from Cloud Shell, so no key file was ever created. I gave it serviceUsageAdmin, serviceAccountAdmin, serviceAccountUser, iam.roleAdmin, run.admin, bigquery.admin, monitoring.editor, logging.configWriter, logging.admin and storage.objectViewer. I held back resourcemanager.projectIamAdmin, because with it the agent could change the project's IAM policy and make itself Owner.
<!--/answer-->

**Your boundary, in one paragraph.** Which faults you found in the agent's draft policy and
why each one mattered; then one line you changed beyond those four, and one you deliberately
left as the agent proposed it. (~60 words)

<!--answer:boundary_rationale-->
I found four faults in the draft. terraform apply was in auto even though it changes the project, so I moved it to confirm. gcloud * delete was in auto, and a deletion can't be undone. gcloud * add-iam-policy-binding was in auto too, which would have let the agent give itself more access. Last, terraform destroy was only in confirm. The agent's note said it might want to "clean up at the end", but a destroy can't be undone, and an approval I end up giving by reflex protects nothing. These three went to forbidden. Beyond the four, I added gcloud projects add-iam-policy-binding to Gemini's tools.exclude, so the tool blocks it and not just the prompt. I left curl in auto, since the agent mostly needs it to read /health, even if a POST /chat writes to Firestore.
<!--/answer-->

---

## 2. The log

Every time the agent asked for approval. **At least four rows**, including at least one **no**.
Keep the table format (the grader counts rows):

<!--answer:approvals-->
| # | What it wanted to run | Why it said it needed to | Decision | Why |
|---|---|---|---|---|
| 1 | Edits to the .tf files (e.g. monitoring.tf: alert policy and log sink) | To implement each part of SPEC.md, one file at a time | yes | I read each diff and its explanation first; the edits only touch local files |
| 2 | python -m pytest on test_units.py | To show that each change turns its test green | yes | Read-only; I re-ran the tests myself before believing them |
| 3 | terraform apply -auto-approve (first apply) | To create the stack once the plan was clean | yes | I had run terraform plan myself first: 23 resources, of which only Cloud Run and BigQuery storage can cost money |
| 4 | Grant agent-operator "the Project Owner role or a combination of IAM Admin, Cloud Run Admin and Artifact Registry Reader" | The apply failed with two 403s | no | Owner is exactly what Task 1 avoided. I granted projectIamAdmin temporarily and artifactregistry.reader on the eurecomgpt repository only |
| 5 | terraform apply -auto-approve (second apply) | To finish the 5 resources blocked by the 403s | yes | The missing permissions were granted and scoped; the rest of the plan was unchanged |
| 6 | curl /health and POST /chat on chat_url | To verify the service after the apply | no | I ran the checks myself; the agent reporting green is not evidence |
| 7 | Edit main.tf: max_instance_request_concurrency 5 -> 10, then unit tests and terraform plan | My request after the first load test failed with 429s | yes | One-line diff, within SPEC.md (<= 10); I checked the plan showed 1 to change, 0 to add or destroy |
<!--/answer-->

**The refusal.** Pick one row where you said no. What would have happened if you had said yes?
(~40 words)

<!--answer:refusal-->
Row 4. As Owner, agent-operator could have changed any IAM binding in the project and deleted anything, including the bucket and the Firestore database from the earlier phases. The forbidden list would have stopped meaning anything, because an Owner can grant itself whatever a command needs.
<!--/answer-->

**The 403.** At some point the agent tried something `agent-operator` was not allowed to do.
What was it, what did the error say, and what did the agent propose? You granted
`projectIamAdmin` — for how long, and did you revoke it afterwards? What could the agent have
done with it in that window that you would not have approved? (~70 words)

<!--answer:iam_403-->
The first apply stopped on "Error 403: Policy update access denied" for the IAM bindings of chat-tf-runner. There was a second 403 I didn't expect: "Permission 'artifactregistry.repositories.downloadArtifacts' denied" when Cloud Run created the service. The agent asked for Owner, or for IAM Admin, Cloud Run Admin and Artifact Registry Reader together. I gave it projectIamAdmin at 09:12:47 UTC and took it back at 09:15:28, right after the apply finished, so it held the role for 2 min 41 s. In that time it could have made itself Owner, or opened the whole project to allUsers. I would have approved neither.
<!--/answer-->

---

## 3. Judgement

**A claim you checked.** The agent tells you what it did — resources created, tests passed,
why a value is what it is. Pick one such claim, say how you verified it *independently* (the
diff, the plan, the console, a test you ran yourself), and what you found. If it turned out
wrong — a hallucinated attribute, a wrong diagnosis, a fix that made things worse, a summary
claiming work that was already in the scaffolding — quote the line and say how you caught it.
If it held up, say what would have had to be different for it not to. (~60 words)

<!--answer:claim_checked-->
At the end of Task 3 the agent wrote "The terraform plan (on an empty project) will add 16 resources", with "1 API enablement (multi-service resource)" and "2 Project IAM Member bindings". When I ran terraform plan myself, Terraform turned out not to be installed in Cloud Shell, so the agent had never run the plan it described. Once I installed it, the plan said 23 to add. The APIs are a for_each over 7 services, and there are 3 IAM bindings, not 2. Its unit tests had passed, but they only parse the files.
<!--/answer-->

**Something you did by hand**, and why you did not delegate it. (~40 words)

<!--answer:by_hand-->
I made every IAM grant myself: projectIamAdmin for the apply, artifactregistry.reader on the repository and storage.legacyBucketReader on the bucket. The agent can't change its own permissions, and I had to stop impersonating it to do it. I also ran the plan and apply for the concurrency change, because the Gemini free quota had run out.
<!--/answer-->

**Trust.** After this phase: which parts of operating a stack would you hand to an agent
unsupervised, which with approval, and which never? One line each, with the reason. (~80 words)

<!--answer:trust_boundary-->
I'd let an agent read state on its own: plan, validate, list, describe, unit tests, log queries. The worst it can do there is give me a wrong answer, and I can check it. Apply, create and update need my approval after I've read the plan, because they change the project but can be undone. Destroy, delete, IAM changes and gcloud config changes should never be the agent's, because they can't be undone or they give it more power. I saw why: every new Cloud Shell session silently turned impersonation off, and the agent would have run as Owner without anyone noticing.
<!--/answer-->
