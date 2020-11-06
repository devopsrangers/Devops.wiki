# HashiCorp Terraform 0.14 Beta

> Terraform 0.14 is now available in beta and features improvements in security, visibility, and stability.

Terraform 0.14 focuses on functionality considered to be core to the infrastructure as code experience, including workflow improvements focused on predictability, and helping practitioners make better decisions about the changes Terraform will make. Following the 0.14 release, we will be focusing on stability as we move toward a Terraform 1.0 release. 

Terraform 0.14 highlights include:  

*   **Sensitive input variables and derived sensitivity**. Configuration authors can now mark input variables as sensitive, and have those values redacted from the Terraform console output. This feature focuses on providing a tool for practitioners to help suppress the output of values from Terraform and infrastructure pipelines using Terraform, into systems that may not have the same controls, e.g. logging and /monitoring. Sensitive input variables provide a building block for protecting sensitive information. 
*   **A new, on-by-default, concise diff.** Terraform 0.12 included a change in the way the plan file and diff was rendered — resulting in notably more verbose output when compared to Terraform 0.11. Terraform 0.14 will ship with [ a new concise diff format](https://discuss.hashicorp.com/t/terraform-0-14-concise-plan-diff-feedback-thread/14004). This feature will allow you to better understand which resources, attributes, and blocks are being modified, and can help you make more informed decisions about which actions Terraform intends to take. When Terraform is run in automation as a part of a deployment pipeline, the concise diff makes it easier to review which changes have occurred over time.
*   **Provider Dependency Lock File.** The provider dependancy lock file can be used to ensure the collection of external dependencies used for a given configuration are consistent. This will help prevent unexpected changes to your infrastructure codebase due to an inadvertent upgrade. This feature takes provider version pinning one step further by creating a lockfile that will prevent accidental upgrades or changes to the version of a provider in use for a given configuration.
*   **Officially supported ARM64 releases for Linux**.

**Getting Started**
-------------------

Here is where to find important getting started information about Terraform 0.14:

*   The [Terraform 0.14 beta guide](https://discuss.hashicorp.com/t/terraform-0-14-beta1-available/15752)

*   Beta documentation for sensitive input variables and handling sensitive values in Terraform

To get started using Terraform 0.14:

*   [Download](https://releases.hashicorp.com/terraform/0.14.0-beta1/) the Terraform 0.14-beta1 release
*   If you are upgrading from a previous release, read the [beta guide](https://discuss.hashicorp.com/t/terraform-0-14-beta1-available/15752) to learn about taking advantage of Terraform 0.14’s new features

As with all pre-release builds, remember that v0.14.0-beta1 may still contain bugs and it should not be used in a production setting. We welcome your feedback on the beta. If you run into an issue, please file a new bug report in GitHub. Please check the [known issues](https://github.com/hashicorp/terraform/issues?q=is%3Aissue+label%3Av0.14) list before filing to see if your issue has already been reported.

To evaluate Terraform 0.14-beta1 as part of your [Terraform Cloud](https://terraform.io/) workflow, please write to [support@hashicorp.com](mailto:support@hashicorp.com) to have Terraform 0.14-beta1 access added to your organization.

Read more here: [https://www.hashicorp.com/blog/announcing-hashicorp-terraform-0-14-beta](https://www.hashicorp.com/blog/announcing-hashicorp-terraform-0-14-beta)

### Content Attribution

This content was originally published by [Kerim Satirli](https://cloudstack.ninja/author/0/ "Read other posts by Kerim Satirli") at [HashiCorp Blog](https://hashicorp.com/blog), and is syndicated here via their RSS feed. You can read the [original post](https://www.hashicorp.com/blog/announcing-hashicorp-terraform-0-14-beta) over there.

