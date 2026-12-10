# xmip-core-report-security

The Security Report: every identity context, its class and where it runs,
and every isolation rule evaluated on it with its result (ADR-0022,
amendment 2026-12-09; ADR-0072). A technology of
[xmip-core-report](https://github.com/xmip-io/xmip-core-report), whose
shared opening it answers through: a `report::whole::Whole`, the `Probe`
of a Quest taking no parameter, opened on a cluster's `cluster.xmip` read
whole and answering one `report::Sheet` of findings. It is mandatory: in the list
on every installation, since an auditor needs it before knowing to ask.

A row per node, since a node's Xmip Service runs its one Host Service in
process: the identity contexts its work runs under, each with its class and
its work, as `configure::residence` reads them from the bindings, and
clauses 3 and 4 evaluated on them by `xcore::Residency`. Different contexts
in one Host Service are a gap, closed by binding the work of all but one to
another node; clause 4 is said where a `highAssurance` context shares a
node, and asks nothing while no configuration selects the `regulated`
profile. Work the nodes place rather than the file binding is a gap too,
since clause 5 decides co-residency before anything starts. The mechanisms
a context is read by are the ones the program composing the installation
links (`report::Installation::mechanisms`).

```rust
use report::Probe;

let answer = report_security::REPORT.open(&installation, None, Some(node))?;
```

xmip-core-operate, the library every surface loads, lists it by `NAME`
and `COVERS` among Xmip's own and carries it into the runtime's list,
which opens it through `xmip_operate.h` section 25 on
every surface: `xmip report Security`, `Get-XmipReport -Name Security`
and the GUI's Reports view.

## Verification

`cargo test -p xmip-core-report-security`: placed work a gap its binding
closes, contexts sharing a Host Service a gap and one alone evidence, and a
row per node of the test cluster opened.
