Retrieves all available permissions

## Example Usage

```
data "hsdp_iam_permissions" "list" {}
```

```
output "all_permissions" {
   value = "${data.hsdp_iam_permissions.list.permissions}"
}
```

## Attributes Reference

The following attributes are exported:

* `permissions` - The list of permissions