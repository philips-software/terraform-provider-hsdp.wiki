# hsdp\_iam\_client

Provides a resource for managing HSDP IAM client of an application under a proposition.

## Example Usage

The following example creates a client

```
resource "hsdp_iam_client" "testclient" {
  name                = "TESTCLIENT"
  description         = "Test client"
  type                = "Public"
  client_id           = "testclient"
  password            = "Password@123"
  application_id      = "${hsdp_iam_application.testtapp.id}"
  global_reference_id = "some-ref-here"

  redirection_uris = [
    "https://foo.bar/auth",
    "https://testapp.cloud.pcftest.com/auth",
  ]

  response_types = ["code id_token"]
}
```

## Argument Reference

The following arguments are supported:

* `name` - (Required) The name of the client
* `description` - (Required) The description of the client
* `type` - (Required) Either `Public` or `Confidential`
* `client_id` - (Required) The client id 
* `password` - (Required) The pasword to use (8-16 chars, at least capital, number, special char)
* `application_id` - (Required) the application ID (GUID) to attach this client to
* `global_reference_id` - (Required) Reference identifier defined by the provisioning user. This reference Identifier will be carried over to identify the provisioned resource across deployment instances (ClientTest, Production). Invalid Characters:- "[&+’";=?()\[\]<>]
* `response_types` - (Required) Array. Examples of response types are "code id\_token", "token id\_token", etc.
* `redirection_uris` - (Required) Array of valid RedirectionURIs for this client

## Attributes Reference

The following attributes are exported:

* `id` - The GUID of the client

## Import

A Client can be imported using `terraform hsdp_iam_client`, e.g.

```
$ terraform import hsdp_iam_client.myclient a-guid
```
