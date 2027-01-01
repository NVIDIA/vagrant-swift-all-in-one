# Legacy AWS provider settings

The [Vagrantfile](Vagrantfile) still has an `aws` provider block. The
[vagrant-aws plugin](https://github.com/mitchellh/vagrant-aws) is archived.
This guide describes the settings for an existing installation.

The AWS provider syncs this checkout to `/vagrant` using rsync with
`--delete`. Keep credentials and private keys outside the checkout.
Even a Git-ignored `localrc` can be copied to the guest. Files created
only in the guest's `/vagrant` can be deleted on the next sync.

## Selecting the provider

If you use `localrc`, source it before setting the following overrides.

- Set `VAGRANT_DEFAULT_PROVIDER=aws` to select AWS for a new environment.
- Set `VAGRANT_BOX` to the name of your AWS placeholder box. The default
  `bento/ubuntu-24.04` is for local VMs. The AMI selects the EC2 image.
- Set `VAGRANT_USERNAME` to the SSH user for your AMI. It defaults to
  `vagrant` and is also passed to the Swift provisioning recipe.

## EC2 and SSH options

The provider block reads these environment variables directly. Specify
the region, AMI and instance type explicitly. The Vagrantfile supplies
no defaults for them.

| Variable | Value |
| --- | --- |
| `AWS_ACCESS_KEY_ID` | Access key ID for the provider. |
| `AWS_SECRET_ACCESS_KEY` | Corresponding secret access key. |
| `AWS_REGION` | Region containing the AMI and key pair. |
| `AWS_AMI` | ID of the machine image in that region. |
| `AWS_INSTANCE_TYPE` | EC2 instance type compatible with the image. |
| `AWS_KEYPAIR_NAME` | EC2 key pair name. |
| `SSH_PRIVATE_KEY_PATH` | Local path to the matching private key. |
| `AWS_SECURITY_GROUPS` | Optional comma-separated groups, e.g. `group-a,group-b`. Spaces are preserved. |
| `AWS_ELASTIC_IP` | Optional Elastic IP address to associate with the instance. |

The provider block sets the instance's `Name` tag to `swift`. It does
not set a session token. If your credentials require one, check that
your installed provider passes it before starting an instance.
