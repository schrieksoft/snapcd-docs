---
title: Upgrading from 1.x to 2.0
weight: 7
sidebar:
  open: false
---

In 2.0 a Namespace can sit inside another Namespace, and the Stack is gone. Each Stack you had is now a Namespace at the top level, with the same id and the same name, and its Namespaces sit inside it. Nothing is lost in the upgrade and nothing has to be recreated.

Your Terraform configuration keeps working unchanged. The Stack resources and the Stack API routes still work against a 2.0 server, and you move off them when you choose. The last section says how.

What does need attention is below, in the order to do it.

## Before the upgrade

### 1. Check your Namespace inputs

This is the one change that can alter infrastructure without an error.

In 1.x a Namespace input was either used by every Module in the Namespace (`UseByDefault`) or only by the Modules that selected it (`UseIfSelected`), and a Module could select it under another name. In 2.0 a Module receives every input of its Namespace and of the Namespaces above it, under the input's own name. A selection does nothing.

Two cases need a look. Both queries run against the server's database, before or after the upgrade.

**A Module that selected an input under another name** no longer gets the variable under that name. A required variable then fails at plan. A variable with a default in the module's code takes that default.

```sql
SELECT ns.Name AS NamespaceName, m.Name AS ModuleName, ni.Name AS NamespaceInputName, mi.Name AS NameInModule
FROM ModuleInputs mi
JOIN NamespaceInputs ni ON ni.Id = mi.NamespaceInputId AND ni.OrganizationId = mi.OrganizationId
JOIN Modules m ON m.Id = mi.ModuleId AND m.OrganizationId = mi.OrganizationId
JOIN Namespaces ns ON ns.Id = m.NamespaceId AND ns.OrganizationId = m.OrganizationId
WHERE mi.Discriminator IN ('ModuleParamFromNamespace', 'ModuleEnvVarFromNamespace') AND mi.Name <> ni.Name
ORDER BY ns.Name, m.Name;
```

For each row, give the Module an input of its own under `NameInModule`, with the value it needs.

**A secret that only some Modules selected** now reaches every Module in the Namespace.

```sql
SELECT ns.Name AS NamespaceName, ni.Name AS InputName, ni.InputKind
FROM NamespaceInputs ni
JOIN Namespaces ns ON ns.Id = ni.NamespaceId AND ns.OrganizationId = ni.OrganizationId
WHERE ni.UsageMode = 'UseIfSelected' AND ni.Discriminator IN ('NamespaceParamFromSecret', 'NamespaceEnvVarFromSecret')
ORDER BY ns.Name, ni.Name;
```

For each row, decide whether that is acceptable. If it is not, move the input from the Namespace to the Modules that need it before you upgrade. After the upgrade there is a second way: an unset input of the same name on a Module, or on a Namespace below, keeps the inherited input away from it.

### 2. Change your notification templates

A template that uses `{{stackName}}` prints nothing in its place after the upgrade, without an error. Replace it with `{{namespaceName}} #{{namespaceNumber}}`. The built-in templates are already changed.

### 3. Rename the preseed setting

If your deployment sets `ProductionDataSeeder:Preseeded:Stack`, rename the section to `ProductionDataSeeder:Preseeded:Namespace`. The keys under it are the same. As an environment variable, `ProductionDataSeeder__Preseeded__Stack__Name` becomes `ProductionDataSeeder__Preseeded__Namespace__Name`.

The old section is ignored without an error. It only matters on a database that has not been seeded yet.

### 4. Let running jobs finish

A job that is part-way through when the server is replaced fails. Open a [Maintenance Mode]({{< relref "guides/maintenance-mode" >}}) window and wait until it reads **Ready for maintenance**.

### 5. Upgrade the Server and every Runner together

A 1.x Runner cannot run a job from a 2.0 Server, and a 2.0 Runner cannot run one from a 1.x Server. Replace all of them in the same window. The Server changes the database when it starts.

## After the upgrade

### In the Dashboard

Stacks are listed as Namespaces at the top level. Every Namespace has a number, and a Module is written as `network #1063 / vpc`. Links and bookmarks of the old form still open.

### On the Runners

A Runner keeps a Module's files in `{Namespace number}/{Module name}`, where it was `{Stack name}/{Namespace name}/{Module name}`. The first job of each Module does a full init. The old directories are not used again and can be deleted.

### In logs

Log lines on the Runner and the Server are labelled `[network #1063 / vpc]`, where they were `[stack.namespace.module]`. A log entry from the API has no `StackId` and no `StackName`, for old jobs too. Change anything that reads either.

### Who may do what

- A Contributor on a Stack is now a Contributor on that top-level Namespace. They can change, delete and move everything below it. They can no longer change the top-level Namespace itself, which needs Owner.
- The role `NamespaceCreator` on a Stack is now `NestedNamespaceCreator` on the top-level Namespace.
- The organization roles `StackCreator`, `StackContributor`, `StackReader` and `StackMetadataReader` are named `NamespaceCreator`, `NamespaceContributor`, `NamespaceReader` and `NamespaceMetadataReader`. Existing assignments keep working under the old names.
- A hold on a Namespace now covers the Namespaces below it.

### Licences

A licence no longer decides which features you have. Single sign-on, the bot check on sign-in, Agents and Missions, Integrations, and the Azure secret store, message bus and email provider all work on every tier, with or without a licence. A licence sets the number of Modules you may have, and nothing else. There is nothing to do.

### Outputs

A Stack kept its Outputs inside it. Each top-level Namespace made from a Stack is set up to do the same: it withholds every Output from outside and exempts itself and the Namespaces below it. Nothing changes unless you change those two settings.

### If you call the API directly

- Every Stack route still works and is marked deprecated in the OpenAPI document. They are removed in the first minor release after 30 April 2027.
- Deleting a Stack that still holds Namespaces is refused. Delete the Namespaces first. Terraform already does it in that order.
- The favourites and colours routes refuse `Stack` as a target type. Existing ones were converted.
- The Stack tables are gone from the database. A report or script that reads `Stacks`, `Namespaces.StackId` or `Secrets.StackId` directly has to read the top-level Namespaces.

## Moving your Terraform configuration

You can stay on your current provider version for as long as the Stack routes exist. To move, upgrade the provider to 1.11.0 first. It has both the old and the new resource types, which a move needs. Provider 2.0.0 removes the old types, so you cannot skip this version.

The `moved` blocks below go from one resource type to another, which needs OpenTofu 1.10 or later. On an engine without that, take the old resource out of the state with `state rm` and import the new one under the same id. Every id stays the same.

The first plan on the new provider shows an update in place on each Namespace, Module and supply. It adds the new settings at their defaults and changes nothing.

### Stacks

Replace each `snapcd_stack` with a `snapcd_namespace` that has no parent, and add a `moved` block so the Stack is kept:

```hcl
resource "snapcd_namespace" "prod" {
  name = "prod"

  default_output_set_downstream_restriction           = "All"
  default_output_set_downstream_restriction_exemption = "OwnNamespaceAndDescendants"
}

moved {
  from = snapcd_stack.prod
  to   = snapcd_namespace.prod
}
```

Set the two `default_output_*` lines as shown. They are what keeps Outputs inside the former Stack, and without them the next plan clears them. The same plan sets `default_state_migration_approval_threshold` to 1, which a Stack did not have.

### Everything that hung off a Stack

Each of these moves the same way, with a `moved` block. Use the id the Stack had as `namespace_id`.

| Was | Now | Also change |
|---|---|---|
| `snapcd_stack_role_assignment` | `snapcd_namespace_role_assignment` | `role_name = "NamespaceCreator"` becomes `"NestedNamespaceCreator"` |
| `snapcd_stack_mission` | `snapcd_namespace_mission` | |
| `snapcd_stack_integration_event` | `snapcd_namespace_integration_event` | |
| `snapcd_runner_stack_supply` | `snapcd_runner_namespace_supply` | add `inherited_by_descendants = true` |
| `snapcd_agent_stack_supply` | `snapcd_agent_namespace_supply` | add `inherited_by_descendants = true` |
| `snapcd_integration_stack_supply` | `snapcd_integration_namespace_supply` | add `inherited_by_descendants = true` |

Without `inherited_by_descendants = true` the next plan narrows the supply to the Modules directly in the top-level Namespace.

### Namespaces and Modules

- On `snapcd_namespace`, rename `stack_id` to `parent_namespace_id` and keep the value. This changes nothing on the server.
- On `snapcd_module`, rename `ignore_namespace_extra_files`, `ignore_namespace_flags` and `ignore_namespace_hooks` to `ignore_inherited_extra_files`, `ignore_inherited_flags` and `ignore_inherited_hooks`.
- Remove `usage_mode` from the Namespace input resources. It has no effect.
- Remove every `snapcd_module_input_from_namespace`. Where one gave the input another name, add a Module input under that name, as in step 1 above.

### Data sources

- `data "snapcd_stack"`: use `data "snapcd_namespace"` with `name` alone, which finds a Namespace at the top level.
- `data "snapcd_stack_secret"`: use `data "snapcd_namespace_secret"`, with the id the Stack had as `namespace_id`.

### Definition inputs

`definition_name = "StackId"` and `"StackName"` still work and give the id and the name of the top-level Namespace. They are deprecated and have no replacement.
