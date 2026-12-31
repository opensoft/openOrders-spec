# openOrders-spec

The **spec leg** of the `openorders` project: requirements, decisions and
acceptance criteria. The implementation lives in
[`opensoft/openOrders-code`](https://github.com/opensoft/openOrders-code).

openOrders manages **standing orders for clinics**. Start with the [overview](requirements/overview.md),
then the [order record](requirements/order-record.md), the [approval rules](requirements/approval.md) and
the clickable [mockup](mockup/index.html). All of them are drafts.

**Clone the assembly root, not this repository.** This leg is mounted as a
submodule at `spec/` inside
[`opensoft/openOrders`](https://github.com/opensoft/openOrders), which
is what pins the commit of this repository that the project currently is:

```sh
git clone --recurse-submodules https://github.com/opensoft/openOrders.git
cd openOrders
make bootstrap
```

Working here directly is fine — it is an ordinary repository with an ordinary
branch. What advancing this leg does NOT do is advance the project: that is a
commit in the assembly root moving the gitlink, `contracts/spec-pin.yaml` and
any workflow `@<sha>` reference together.

Being the spec leg confers no authority over specifications. The split is
navigation; authority travels in grants, and a project that keeps spec and
code in one repository is reviewed identically.

Topic: `xf-project-openorders`.
