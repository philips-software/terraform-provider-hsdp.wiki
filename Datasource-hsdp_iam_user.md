Provides details of a given HSDP IAM user. Note that it is not recommended to do extensive user management via the provider. Typically it is used to manage test users. Please use the Self service IAM UI that HSDP provides for day to day user management.

## Example Usage

```
data "hsdp_iam_user" "john" {
  username = "john.doe@1e100.io"
}
```

```
output "johns_uuid" {
   value = "${data.hsdp_iam_user.john.uuid}"
}
```

## Argument Reference

The following arguments are supported:

* `username` - (Required) The username/email of the user in HSDP IAM

## Attributes Reference

The following attributes are exported:

* `uuid` - The UUID of the user

## Error conditions

If the user does not fall under the given organization administration lookup may fail. In that case the lookup will return the following error

`responseCode: 4010`