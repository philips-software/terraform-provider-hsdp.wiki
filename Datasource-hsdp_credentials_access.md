Gets credentials for an S3 Credentials access

## Example Usage

```
data "hsdp_credentials_access" "my_access" {
   product_key = var.product_key
   username = "my_iam_login"
   password = "MyP@ssw0rd"
}
```

```
output "s3_credentials" {
   value = "${data.hsdp_credentials_access.my_access.access}"
}
```

## Attributes Reference

The following attributes are exported:

* `access` - JSON response to access request