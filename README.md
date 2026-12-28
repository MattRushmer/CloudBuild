# My Project
Diagrams: 
<img width="2720" height="1520" alt="azure_private_openai_architecture" src="https://github.com/user-attachments/assets/0028fa5f-ef6f-4e80-a211-5d16ba9918b9" />

<img width="2720" height="1520" alt="aws_private_bedrock_architecture" src="https://github.com/user-attachments/assets/a746346a-1382-4aba-a4da-dfdd931391ad" />




# CloudBuild: Private Access to Azure OpenAI and Amazon Bedrock

> **Status:** Planning. Architecture diagrams are done; the build hasn't started.

CloudBuild builds the same pattern on two clouds: a managed large language model (LLM) service that can only be reached from inside a private network. On Azure that's **Azure OpenAI behind a private endpoint**. On AWS it's **Amazon Bedrock behind an interface VPC endpoint**.

Making an LLM call is the easy part. The real goal is to prove, with tests and saved evidence, that the call never leaves the private network, and to compare how each cloud makes that happen.

## Why build this

- Organisations adopting generative AI often need prompts and responses kept off the public internet, with no public endpoint to attack and no API keys to leak.
- It covers the parts of cloud security that are easy to get wrong: private DNS, network filtering, identity-based access and least privilege.
- Building it twice shows which concepts carry over between clouds and which don't.

## Goals

1. The model API can only be reached from inside the VNet or VPC.
2. No API keys. Callers sign in with Microsoft Entra ID (Azure) and IAM roles (AWS).
3. Only the test client can reach the endpoint, not everything else in the network.
4. Every claim is backed by a test with saved output (see [Verification](#verification)).
5. Everything is built with Terraform: one command to build it, one to tear it down.

**Out of scope for now:** a user-facing app, multi-region failover and on-premises or VPN connectivity. Some of these are [stretch goals](#stretch-goals).

---

## Architecture

The diagrams show the core request path. Rows marked *Added* in the tables are extra pieces needed to build and test it: a client machine, private DNS and identity. They go into the next version of the diagrams.

### Azure: Azure OpenAI over Private Link

<img width="2720" height="1520" alt="azure_private_openai_architecture" src="https://github.com/user-attachments/assets/0028fa5f-ef6f-4e80-a211-5d16ba9918b9" />

| Component | Purpose | Key settings |
|---|---|---|
| Resource group `rg-cloudbuild` | Holds everything, so deleting it removes the whole build | Region: Australia East (see [Region choice](#region-choice)) |
| Virtual network `vnet-cloudbuild` | Private address space | `10.10.0.0/16` |
| Subnet `snet-endpoints` | Holds the private endpoint | `10.10.1.0/24`. Private endpoint network policies **enabled**, so the NSG applies to the endpoint |
| NSG `nsg-endpoints` | Filters traffic to the endpoint | Allow TCP 443 from `snet-client`. Add an explicit deny for other VNet traffic, because the default rules allow all of it |
| Private endpoint `pe-openai` | Gives Azure OpenAI a private IP inside the subnet | Target sub-resource: `account` |
| Azure OpenAI `oai-cloudbuild-<suffix>` | The model service | Custom subdomain set. Public network access **disabled**. Local (key) authentication **disabled** |
| Model deployment | The model being called | A small, low-cost chat model offered for Standard deployment in the region |
| *Added:* Private DNS zone `privatelink.openai.azure.com` | Makes the resource's normal hostname resolve to the private IP | Linked to the VNet and attached to the endpoint with a DNS zone group |
| *Added:* Subnet `snet-client` and test VM | A machine inside the network to call from | `10.10.2.0/24`. Ubuntu with no public IP and a system-assigned managed identity |
| *Added:* Role assignment | Lets the VM call the model without a key | `Cognitive Services OpenAI User`, scoped to the OpenAI resource only |
| *Added:* Azure Bastion (Developer SKU) | Shell access to the VM without a public IP | Free tier |

**Request path**

1. The VM calls `https://oai-cloudbuild-<suffix>.openai.azure.com`.
2. Public DNS returns a CNAME to `oai-cloudbuild-<suffix>.privatelink.openai.azure.com`. The linked private DNS zone answers with the endpoint's private IP, for example `10.10.1.4`.
3. The NSG on `snet-endpoints` allows port 443 from `snet-client`.
4. The private endpoint carries the request over Private Link, on Microsoft's network, to Azure OpenAI.
5. Azure OpenAI checks that the VM's Entra ID token holds the role. A request that arrives from the public internet is rejected, because public access is off.

### AWS: Amazon Bedrock over AWS PrivateLink

<img width="2720" height="1520" alt="aws_private_bedrock_architecture" src="https://github.com/user-attachments/assets/a746346a-1382-4aba-a4da-dfdd931391ad" />

| Component | Purpose | Key settings |
|---|---|---|
| AWS account and Region | Ownership and location | `ap-southeast-6` (Auckland). See [Region choice](#region-choice) |
| VPC `vpc-cloudbuild` | Private address space | `10.20.0.0/16`. DNS support and DNS hostnames **enabled**, which endpoint private DNS needs. No internet gateway and no NAT |
| Private subnet | Holds the endpoint's network interface and the test instance | `10.20.1.0/24`. One Availability Zone for the lab; add a second for resilience |
| Security group `sg-bedrock-endpoint` | Filters traffic to the endpoint | Inbound TCP 443 from `sg-client` only |
| Interface endpoint `com.amazonaws.<region>.bedrock-runtime` | Private path to the Bedrock runtime API | Private DNS enabled, with a custom endpoint policy |
| Endpoint policy | Limits what can pass through the endpoint | Allows `bedrock:InvokeModel` and `bedrock:InvokeModelWithResponseStream` for the client role and the chosen model only |
| *Added:* IAM role `cloudbuild-bedrock-client` | Identity for the test instance | Allows invoking the chosen model. **Denies** it unless `aws:SourceVpce` is this endpoint |
| *Added:* Test EC2 instance and `sg-client` | A machine inside the VPC to call from | Amazon Linux 2023 (AWS CLI included), with no public IP |
| *Added:* Endpoints `ssm`, `ssmmessages` and `ec2messages` | Session Manager shell access without internet | Private DNS enabled, using the same endpoint security group |

**Request path**

1. The instance runs `aws bedrock-runtime converse`, which calls `bedrock-runtime.<region>.amazonaws.com`.
2. With private DNS on the endpoint, that name resolves to the endpoint's private IP in the subnet.
3. `sg-bedrock-endpoint` allows port 443 from `sg-client`.
4. PrivateLink carries the request to Bedrock. The endpoint policy **and** the role's IAM policy must both allow it.
5. Bedrock runs the model. With a cross-Region inference profile, the request may be processed in another Region in the same geography.

---

## The key difference: how "private" is enforced

**Azure closes the public door.** The Azure OpenAI resource is yours and has its own public endpoint. Setting public network access to *Disabled* turns that endpoint off, which leaves the private endpoint as the only way in. This is a **network** control.

**AWS can't close the public door, so it checks identity.** Bedrock's public endpoint is shared by every AWS customer in the Region and can't be switched off. The interface endpoint adds a private path, but valid credentials would still work over the public one. To make the private path the only path, add an **identity** control: an IAM deny on invoke calls that don't arrive through your endpoint.

```json
{
  "Sid": "DenyBedrockOutsideEndpoint",
  "Effect": "Deny",
  "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
  "Resource": "*",
  "Condition": { "StringNotEquals": { "aws:SourceVpce": "vpce-xxxxxxxxxxxxxxxxx" } }
}
```

The Converse API is authorised with these same two actions, so this one statement covers both `InvokeModel` and `Converse`.

Explaining and proving this difference is one of the main outcomes of the project.

## Azure and AWS mapping

| Concept | Azure | AWS |
|---|---|---|
| Ownership and billing boundary | Subscription | Account |
| Grouping for lifecycle | Resource group | Tags and Terraform state (no direct equivalent) |
| Private network | Virtual network (VNet) | VPC |
| Network filter | NSG (attached to a subnet or NIC) | Security group (attached to the endpoint's network interface) |
| Private connection to the service | Private endpoint | Interface VPC endpoint |
| Private name resolution | Private DNS zone linked to the VNet | Endpoint private DNS (a hidden Route 53 zone that AWS manages) |
| Model service | Azure OpenAI | Amazon Bedrock |
| Turning off public access | `publicNetworkAccess = Disabled` | Not possible. Use an IAM deny with `aws:SourceVpce` instead |
| Keyless authentication | Entra ID with a managed identity | IAM role with an instance profile |
| Limiting what the endpoint allows | Azure RBAC on the resource | Endpoint policy plus IAM policy |
| Shell access to a private machine | Azure Bastion (Developer SKU) | Systems Manager Session Manager |

## Security controls

| Risk | Azure control | AWS control |
|---|---|---|
| Model API reachable from the internet | Public network access disabled | IAM deny unless the request comes through `aws:SourceVpce` |
| Stolen or leaked API key | Local authentication disabled, so only Entra ID works | No long-lived keys; the instance role issues temporary credentials |
| Other machines in the network reach the endpoint | NSG allows 443 from `snet-client` only | Endpoint security group allows 443 from `sg-client` only |
| Permissions broader than needed | `Cognitive Services OpenAI User` (inference only), scoped to one resource | Role and endpoint policy limited to invoke actions on one model |
| Test machine exposed | No public IP; access through Bastion | No public IP, internet gateway or NAT; access through Session Manager |
| Secrets committed to the repo | `*.tfstate` and `*.tfvars` in `.gitignore` | Same |
| Forgotten resources and surprise bills | Budget alert and teardown checklist | AWS Budgets alert and teardown checklist |

## Region choice

**Azure: Australia East.** New Zealand North isn't a Microsoft Foundry region yet, and Australia East is. Before building, check which models are offered for Standard deployment there, because availability changes.

**AWS: Asia Pacific (New Zealand), `ap-southeast-6`.** Bedrock launched there in March 2026 and uses cross-Region inference, so a request sent to Auckland may be processed in Auckland, Sydney or Melbourne. This means:

- Call the model through an `au.` inference profile, not the bare model ID.
- The IAM and endpoint policies must allow the inference profile **and** the foundation model in each destination Region. The client role may also need `bedrock:GetInferenceProfile`.
- Confirm the runtime endpoint service exists before building:
  ```bash
  aws ec2 describe-vpc-endpoint-services --region ap-southeast-6 \
    --filters Name=service-name,Values=com.amazonaws.ap-southeast-6.bedrock-runtime
  ```
- If this gets fiddly, Sydney (`ap-southeast-2`) is the simpler fallback.

---

## Planned repo layout

```
CloudBuild/
├── README.md
├── .gitignore              # .terraform/, *.tfstate*, *.tfvars
├── docs/
│   ├── diagrams/           # PNG exports and source files
│   ├── decisions.md        # Short log of design decisions and why
│   └── evidence/           # Test output and screenshots
├── azure/
│   ├── main.tf             # Provider, resource group, random suffix
│   ├── network.tf          # VNet, subnets, NSG
│   ├── openai.tf           # Azure OpenAI resource and model deployment
│   ├── private-link.tf     # Private endpoint, DNS zone, VNet link
│   ├── client.tf           # Test VM, managed identity, role assignment
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars.example
├── aws/
│   ├── main.tf             # Provider and tags
│   ├── network.tf          # VPC, subnet, security groups
│   ├── endpoints.tf        # bedrock-runtime and SSM interface endpoints
│   ├── iam.tf              # Client role, instance profile, policies
│   ├── client.tf           # Test EC2 instance
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars.example
└── tests/
    ├── azure-checks.sh
    └── aws-checks.sh
```

## Build plan

### Phase 0: Setup
- [ ] Azure subscription and AWS account ready; Azure CLI, AWS CLI and Terraform installed
- [ ] Budget alerts on both clouds
- [ ] Tagging convention: `project=cloudbuild`, `owner=<you>`, `expires=<date>`
- [ ] `.gitignore` in place before the first `terraform apply`
- [ ] AWS: if using a Claude model, complete Anthropic's one-time use form in the Bedrock console (other serverless models are enabled by default)

### Phase 1: Azure network
- [ ] Resource group, VNet and the two subnets
- [ ] NSG on `snet-endpoints`: allow 443 from `10.10.2.0/24`, deny other VNet inbound
- [ ] Enable private endpoint network policies on `snet-endpoints` (they're off by default, and NSG rules don't apply to the endpoint without them)

### Phase 2: Azure OpenAI, made private
- [ ] Azure OpenAI resource with a custom subdomain, public access off and key authentication off
- [ ] Model deployment
- [ ] Private endpoint in `snet-endpoints` (sub-resource `account`)
- [ ] Private DNS zone, VNet link and DNS zone group

### Phase 3: Azure test client
- [ ] Ubuntu VM in `snet-client` with no public IP and a system-assigned identity
- [ ] `Cognitive Services OpenAI User` role assignment on the OpenAI resource
- [ ] Connect through Bastion Developer and run tests A1 to A5

### Phase 4: AWS network
- [ ] VPC with DNS support and hostnames, a private subnet, and no internet gateway or NAT
- [ ] `sg-client` with no inbound rules, and `sg-bedrock-endpoint` allowing 443 from `sg-client`

### Phase 5: Bedrock, made private
- [ ] `bedrock-runtime` interface endpoint with private DNS and a custom endpoint policy
- [ ] `cloudbuild-bedrock-client` role (allow plus the deny-outside-endpoint statement) and instance profile
- [ ] `ssm`, `ssmmessages` and `ec2messages` endpoints for Session Manager

### Phase 6: AWS test client
- [ ] Amazon Linux 2023 instance with the instance profile and no public IP
- [ ] Connect with Session Manager and run tests B1 to B5

### Phase 7: Write-up
- [ ] Save test output and screenshots to `docs/evidence/`
- [ ] Update the diagrams with the *Added* pieces
- [ ] Fill in [Results](#results) and [Lessons learned](#lessons-learned)

### Phase 8: Teardown
- [ ] `terraform destroy` in both folders
- [ ] Azure: purge the soft-deleted OpenAI resource, or set `purge_soft_delete_on_destroy`, so the name can be reused
- [ ] Check both consoles for leftovers such as endpoints, disks and IP addresses

## Key settings (Terraform sketch)

**Azure**: the settings that make the service private.

```hcl
provider "azurerm" {
  features {
    cognitive_account {
      purge_soft_delete_on_destroy = true # frees the name on destroy
    }
  }
}

resource "azurerm_subnet" "endpoints" {
  name                              = "snet-endpoints"
  resource_group_name               = azurerm_resource_group.main.name
  virtual_network_name              = azurerm_virtual_network.main.name
  address_prefixes                  = ["10.10.1.0/24"]
  private_endpoint_network_policies = "Enabled" # so the NSG applies to the endpoint
}

resource "azurerm_cognitive_account" "openai" {
  name                          = "oai-cloudbuild-${random_string.suffix.result}"
  location                      = azurerm_resource_group.main.location
  resource_group_name           = azurerm_resource_group.main.name
  kind                          = "OpenAI"
  sku_name                      = "S0"
  custom_subdomain_name         = "oai-cloudbuild-${random_string.suffix.result}"
  public_network_access_enabled = false # private endpoint only
  local_auth_enabled            = false # Entra ID only, no API keys
}
```

**AWS**: the private path to Bedrock.

```hcl
resource "aws_vpc_endpoint" "bedrock_runtime" {
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.${var.region}.bedrock-runtime"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = [aws_subnet.private.id]
  security_group_ids  = [aws_security_group.bedrock_endpoint.id]
  private_dns_enabled = true
  policy              = data.aws_iam_policy_document.bedrock_endpoint.json
}
```

---

## Verification

Each test is run, and its output is saved to `docs/evidence/`.

| # | Test | How | Pass if |
|---|---|---|---|
| A1 | Name resolves privately | `getent hosts oai-cloudbuild-<suffix>.openai.azure.com` on the VM | Returns a `10.10.1.x` address |
| A2 | Call works from inside | Managed identity token, then a chat request (below) | HTTP 200 with a reply |
| A3 | Call blocked from outside | Same request from a laptop, with a token from `az account get-access-token` | HTTP 403 because public access is disabled |
| A4 | Keys refused | Request with an `api-key` header | Rejected, because key authentication is off |
| A5 | NSG enforced | Remove the allow rule, or call from another subnet | Connection times out |
| B1 | Name resolves privately | `getent hosts bedrock-runtime.ap-southeast-6.amazonaws.com` on the instance | Returns a `10.20.1.x` address |
| B2 | Call works from inside | `aws bedrock-runtime converse` (below) | Model reply returned |
| B3 | Call blocked from outside | Assume `cloudbuild-bedrock-client` from a laptop and run the same command | `AccessDeniedException` from the explicit deny |
| B4 | Endpoint policy enforced | From the instance, invoke a model the policy doesn't allow | `AccessDeniedException` |
| B5 | Security group enforced | Remove the 443 rule from `sg-bedrock-endpoint` | Connection times out |
| X1 | *Stretch:* no internet needed | Block all internet egress from both clients, then repeat A2 and B2 | Both calls still succeed |

For B3, the role's trust policy must also allow your own IAM user to assume it. The deny only applies to that role, not to your admin user, so the test has to use the role.

**Azure, on the VM.** The token comes from the managed identity, so no secrets are stored on the machine.

```bash
TOKEN=$(curl -s -H "Metadata: true" \
  "http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01&resource=https://cognitiveservices.azure.com" \
  | python3 -c 'import sys, json; print(json.load(sys.stdin)["access_token"])')

curl -s "https://oai-cloudbuild-<suffix>.openai.azure.com/openai/v1/chat/completions" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"model": "<deployment-name>", "messages": [{"role": "user", "content": "Reply with one word: private"}]}'
```

**AWS, in a Session Manager shell.** Credentials come from the instance role.

```bash
aws bedrock-runtime converse --region ap-southeast-6 \
  --model-id <au-inference-profile-id> \
  --messages '[{"role": "user", "content": [{"text": "Reply with one word: private"}]}]'
```

## Costs and teardown

Most of the cost is hourly charges for resources left running, not model tokens. The plan is to build, test, save the evidence and destroy everything in the same session.

| Cloud | Charged while running | Notes |
|---|---|---|
| Azure | Private endpoint (hourly plus per GB), test VM, private DNS zone, model tokens | Bastion Developer is free. Use the smallest B-series VM |
| AWS | Each interface endpoint, per Availability Zone per hour plus per GB; test instance; model tokens | 4 endpoints (Bedrock plus 3 for SSM) in 1 AZ. At the us-east-1 rate of US$0.01 per hour each, that's about US$0.04 per hour, or roughly US$29 a month if left on |

Check current prices for your Region in the [Azure pricing calculator](https://azure.microsoft.com/pricing/calculator/) and on [AWS PrivateLink pricing](https://aws.amazon.com/privatelink/pricing/).

## Stretch goals

- **Real app in front:** an Azure Function or App Service with VNet integration, and a Lambda function in the VPC.
- **Guardrails as code:** an Azure Policy that blocks Azure OpenAI resources with public access, and an AWS SCP that denies Bedrock calls from outside VPC endpoints.
- **Logging:** Azure diagnostic settings sent to Log Analytics, and Bedrock model invocation logging to CloudWatch Logs (which needs a `logs` endpoint).
- **CI:** GitHub Actions using OIDC federation, so no cloud secrets are stored in GitHub, running `terraform validate`, `tflint` and `checkov` on every pull request.
- **Cross-cloud:** a site-to-site VPN between the VNet and the VPC.

## Results

_To be filled in after the build:_ test output, screenshots and the real cost of one build, test and destroy cycle.

## Lessons learned

_To be filled in:_ what broke, what was surprising and what to do differently next time.

## References

**Azure**
- [Configure virtual networks and private endpoints for Azure AI services](https://learn.microsoft.com/azure/ai-services/cognitive-services-virtual-networks)
- [Manage network policies for private endpoints](https://learn.microsoft.com/azure/private-link/disable-private-endpoint-network-policy)
- [Disable local authentication in Azure AI services](https://learn.microsoft.com/azure/ai-services/disable-local-auth)
- [Custom subdomain names for Azure AI services](https://learn.microsoft.com/azure/ai-services/cognitive-services-custom-subdomains)
- [Azure OpenAI v1 API](https://learn.microsoft.com/azure/ai-foundry/openai/api-version-lifecycle)
- [Microsoft Foundry region support](https://learn.microsoft.com/azure/foundry/reference/region-support)
- [Azure Bastion Developer quickstart](https://learn.microsoft.com/azure/bastion/quickstart-developer-sku)

**AWS**
- [Bedrock interface VPC endpoints (AWS PrivateLink)](https://docs.aws.amazon.com/bedrock/latest/userguide/vpc-interface-endpoints.html)
- [Use AWS PrivateLink to set up private access to Amazon Bedrock](https://aws.amazon.com/blogs/machine-learning/use-aws-privatelink-to-set-up-private-access-to-amazon-bedrock)
- [Simplified model access in Amazon Bedrock](https://aws.amazon.com/blogs/security/simplified-amazon-bedrock-model-access)
- [Amazon Bedrock in Asia Pacific (New Zealand)](https://aws.amazon.com/blogs/machine-learning/run-generative-ai-inference-with-amazon-bedrock-in-asia-pacific-new-zealand/)
- [Systems Manager VPC endpoints for private instances](https://aws.amazon.com/premiumsupport/knowledge-center/ec2-systems-manager-vpc-endpoints)
- [Data perimeters: allow access only from expected networks](https://aws.amazon.com/blogs/security/establishing-a-data-perimeter-on-aws-allow-access-to-company-data-only-from-expected-networks)
