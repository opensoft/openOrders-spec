# The standing order record

Status: draft

| Part | Fields |
|---|---|
| **Identity** | ID, clinic, title, version, state, what it replaces |
| **In plain words** | One sentence: who gets what, when, and who does it |
| **What it allows** | The exact action, its limits, how often, and the most times per patient |
| **Who it covers** | Places, patient groups and each criterion |
| **Who it never covers** | Exclusions, and what makes it stop partway |
| **Each criterion** | The question, its source in the record, how old the information may be, and whether an automatic check or a person's judgement answers it |
| **Who may do what** | The roles that may match a patient, and the roles that may act |
| **After the action** | Documentation, what to watch, who is told, and how to undo or correct it |
| **When it goes wrong** | Escalation, and the person reached at any hour |
| **Why** | Evidence with sources, the expected benefit, the known risks, and what isn't known |
| **Links** | Orders that it conflicts with, overlaps or leads to |
| **Approval** | Who proposed it, who approved it, their role and license, the date, the review date and the end date |
| **Results** | Matches, corrections, when providers chose differently and why, and harm reports |

**States:** proposed, sent back, denied, approved, active, suspended, ended, replaced, retired.

An approved version never changes. Any edit makes a new version, which needs its own approval.

## How orders affect each other

| Kind | Meaning | Blocks approval |
|---|---|---|
| **Conflict** | Two orders tell people to do opposite things for the same patient | Yes |
| **Repeat** | Two orders would do the same thing twice | Yes, if it could cause harm |
| **Chain** | One order's result starts another | No, but the whole chain is shown |
| **Hidden** | A broader order always applies first, so this one is never used | No |
| **Gap** | No order covers some patients, although similar patients are covered | No |

Automatic checks compare criteria, actions and limits. An AI reviewer may also look for conflicts of
meaning. Neither can prove that no conflict exists, so the app says "none found" and never "none".
