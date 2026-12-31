# openOrders: standing orders for clinics

Status: draft. Not reviewed by a medical director or a lawyer, and not for use with patients.

openOrders helps a medical director review, approve and keep track of a clinic's standing orders, and
shows how the orders affect each other.

## Terms

"Standing order" has more than one meaning in US health care. These are the meanings used here.

| Term | Covers | Approved by |
|---|---|---|
| **Standing order** | Every patient who meets written criteria, without the prescriber assessing each one first | The clinic's medical director |
| **Patient-specific order** | One named patient, after a provider assessed them. It may repeat or have conditions | That patient's provider |
| **Protocol** | How to do something. It gives no permission by itself | The clinic |
| **Treatment plan** | One patient's care: diagnosis, goals and treatments | That patient's provider |

openOrders holds standing orders. A standing order is never a patient's treatment plan and never changes one.

| Person | May do |
|---|---|
| **Medical director** | Approve, deny, change or stop a standing order |
| **Alternate** | The same while the medical director is away, within their designation |
| **Provider** | Diagnose, and choose a patient's treatment |
| **Clinical staff** | Judge whether a patient fits a standing order that names their role, and act on it |

## The product

- It works by itself. It doesn't need a particular chart, practice or AI system.
- A person can write an order. An AI assistant may also draft one, or look for conflicts.
- A licensed medical director, or the alternate, approves every order.

## Two modes

| Mode | Records | Use |
|---|---|---|
| **Synthetic** | Made-up records | Development, demonstrations, training and the first test of every order |
| **Connected** | The clinic's own records | Testing an order on past records before it is used |

- One mode covers the whole installation and is always shown. The two kinds of records never mix.
- Connected mode only reads records. It needs the clinic's privacy and legal approval first.
- The planned route for records is openHealthHub, for example from openChart. That connection isn't built.

## First version

- Records orders and versions, shows conflicts, and takes the medical director's decision.
- Starts with a clinic's existing standing orders, entered and checked by staff.
- Works in synthetic mode only.
- Doesn't match real patients, act on an order or change a chart.

## Screens

The [mockup](../mockup/index.html) shows five screens with made-up examples: orders to decide, one order,
how orders connect, what an order touches, and active orders.
