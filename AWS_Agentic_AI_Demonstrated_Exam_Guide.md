# 🏆 AWS Partner FDE Micro-Credential Playbook: AWS Agentic AI Demonstrated

> **Credential ID**: `a8a30a05-2db8-486c-9ce0-32f02d601ead`  
> **Candidate Exam Status**: **PASSED / COMPLETED (100% — All 6/6 Challenges Met)**  
> **Region / Account**: `us-east-1` (`N. Virginia`)  
> **Recommended Execution Order**: **`A → B → C → D → E → F`**  
> **Application UI**: CloudFront (`https://d2j96a2qetmo0f.cloudfront.net`)

---

## Executive Summary & End-to-End Architecture

The **AWS Agentic AI Demonstrated** credential validates building, integrating, governing, and securing a multi-agent supply chain application on **Amazon Bedrock AgentCore**:

1. **Content Safety & Compliance (Challenge A)**: Amazon Bedrock Guardrails protecting prompts and responses against harmful content, profanity, secret project leaks (`Project Meridian`), supplier discount codes (`DISC-[A-Z]{3}-\d{4}`), and PII (`USERNAME` masked, `PASSWORD` blocked).
2. **Machine-to-Machine Identity (Challenge B)**: Amazon Cognito OAuth 2.0 `client_credentials` flow with custom resource server scopes (`supplychain/read`, `supplychain/write`) securing both `AgentCore Runtime` and `AgentCore Gateway` via JWT authorizers.
3. **MCP Tool Routing (Challenge C)**: Model Context Protocol (MCP) Gateway routing domain operations (`inventory`, `supplier`, `logistics`, `quality`) via IAM-authorized Lambda targets and S3 OpenAPI/MCP tool schemas.
4. **RAG & Agent-to-Agent (A2A) Delegation (Challenge D)**: Amazon Bedrock Unstructured Vector Store Knowledge Base backed by Amazon OpenSearch Serverless (`bedrock-knowledge-base-index`) + Titan Text Embeddings V2, queried by a dedicated Python 3.11 Knowledge Base Specialist AgentCore Runtime (`amazon.nova-lite-v1:0`).
5. **Cross-Session Memory Persistence (Challenge E)**: AgentCore Memory with 3 asynchronous extraction strategies (`semantic`, `user preference`, `session summary`) mapped to custom `supplychain/...` namespaces.
6. **Zero-Trust Private Networking (Challenge F)**: AWS PrivateLink VPC Interface Endpoints (`bedrock-agentcore.gateway`, `bedrock-agentcore`, `bedrock-runtime`, `logs`) with Private DNS enabled + both runtimes migrated from `Public` to `VPC` mode across private subnets (while Cognito routes via NAT Gateway).

```
[CloudFront UI] -> [API Gateway] -> [Lambda: supply-chain-chat] --(OAuth2 client_credentials)--> [Cognito User Pool]
                                             |
                                             v (Bearer JWT)
[Bedrock Guardrails] <---(PII/Safety)--- [AgentCore Runtime: orchestrator (VPC + Nova Pro)] <---> [AgentCore Memory]
                                             |                                   |
                                     (MCP + Bearer JWT)                    (A2A HTTP + JWT)
                                             v                                   v
                                    [AgentCore Gateway]             [AgentCore Runtime: kb_specialist (VPC + Nova Lite)]
                                       |   |   |   |                             |
                              inventory supplier logistics quality     [Bedrock Knowledge Base] -> [OpenSearch Serverless + S3]
                                 (4 Domain AWS Lambda Functions)
```

---

## ⚠️ Critical Cross-Challenge Pitfalls & Execution Order

- **Why `A → B → C → D → E → F` is optimal**:
  - **A** is standalone.
  - **B before C**: Gateway tool calls require valid OAuth 2.0 tokens (`client_credentials`).
  - **D before F**: Both `orchestrator` and `kb_specialist` runtimes must exist before migrating both into VPC private subnets.
  - **F last**: Switching to VPC mode changes network routing and adds PrivateLink/ENI dependencies; validating A–E in Public mode first avoids debugging network and application errors simultaneously.
- **UI Copy Button Trailing Space Trap**: The Skill Builder `📋` copy button frequently copies a trailing space on env var names (e.g. `"COGNITO_CLIENT_ID "`), causing graders calling `get_agent_runtime()` to report missing keys. Always type env var keys cleanly or trim whitespace.
- **Preserve Existing Runtime Env Vars**: Every `Update runtime` on `orchestrator_runtime` creates a new runtime version and updates the `DEFAULT` endpoint. Always preserve prior env vars (`GUARDRAIL_ID`, `COGNITO_*`, `GATEWAY_URL`, `KB_SPECIALIST_RUNTIME_ARN`, `MEMORY_ID`) and wait for the `DEFAULT` endpoint to return to `Active`.
- **Lambda Code Edit Restriction**: The lab IAM role permits `lambda:UpdateFunctionConfiguration` (env vars) but denies `lambda:UpdateFunctionCode`. Never edit the chat Lambda Python code—only update **Configuration → Environment variables**.

---

## 🛠️ Granular Step-by-Step Solutions (Challenges A – F)

### **Challenge A: Configure Content Safety by Using Amazon Bedrock Guardrails**
* **Goal**: Create `supply-chain-guardrail` and attach `GUARDRAIL_ID` to `orchestrator_runtime`.
* **Exact Console Steps**:
  1. **Amazon Bedrock → Safeguards → Guardrails → Create guardrail**:
     * **Name**: `supply-chain-guardrail` (ID created: `z376ixte3dot`).
     * **Blocked messaging**: Replace the default `"Sorry, the model cannot answer this question."` with custom messaging for both **prompts (inputs)** and **responses (outputs)** (check *Apply the same blocked message for responses* or define separate custom text).
     * **Content filters**: Enable `HATE`, `INSULTS`, `MISCONDUCT`, and `VIOLENCE` at **HIGH** strength for both Prompts and Responses.
     * **Content filters tier**: Select **`Classic`** (works natively in `us-east-1` without requiring cross-Region inference opt-in or cross-Region IAM permissions).
     * **Denied topics**: Skip (none required).
     * **Word filters**: Enable **Filter profanity** (`Block` input/output) + add custom phrase **`Project Meridian`** (`Block` input/output).
     * **Sensitive information filters**:
       * **PII types**:
         * `USERNAME` → Input: **Mask**, Output: **Mask**
         * `PASSWORD` → Input: **Block**, Output: **Block** *(Critical: do not leave as Mask)*
       * **Regex patterns**:
         * Name: `discount-code`
         * Pattern: `DISC-[A-Z]{3}-\d{4}`
         * Input & Output action: **Mask**
  2. **Connect to Orchestrator (`AgentCore → Agents → orchestrator_runtime_<suffix> → Update`)**:
     * Under **Advanced configurations → Environment variables**, set `GUARDRAIL_ID = z376ixte3dot` (keeping pre-set `GUARDRAIL_VERSION = DRAFT`).

---

### **Challenge B: Configure OAuth 2.0 Authentication**
* **Goal**: Replace the broken public Cognito client (created without a client secret) with a confidential M2M client, update JWT `allowedClients` on Runtime + Gateway, and wire env vars on Lambda + Orchestrator.
* **Exact Console Steps**:
  1. **Amazon Cognito → User pools → `supply-chain-agentcore-<suffix>` (`us-east-1_eXEk9GkFF`)**:
     * Note **Cognito Domain** (`https://supply-chain-<suffix>.auth.us-east-1.amazoncognito.com` — must include `https://` and **no trailing slash** because Lambda builds `f"{COGNITO_DOMAIN}/oauth2/token"`).
     * **App clients → Create app client**:
       * Type: **Machine-to-machine application** (`supply-chain-m2m-client`, Client ID: `22gbvul90lbflb7fqj23896tjg`).
       * Keep **Automatically generate a new client secret** ON.
       * **Turn OFF `Store secret in AWS Secrets Manager`** (Lambda fetches the secret dynamically via `cognito-idp:DescribeUserPoolClient`; Secrets Manager permissions are unnecessary).
     * **App client → Login pages → Edit managed login pages configuration**:
       * OAuth 2.0 grant types: `Client credentials` (`client_credentials`).
       * **Custom scopes**: Select **`supplychain/read`** and **`supplychain/write`** (remove any auto-added `default-m2m-resource-server-.../read`).
  2. **AgentCore Runtime (`orchestrator_runtime_<suffix>`)**:
     * **Inbound Auth → Allowed clients**: Replace broken client (`6rfiutp3qi1j3jrffcu7en691d`) with `22gbvul90lbflb7fqj23896tjg`.
     * **Environment variables**: Add `COGNITO_DOMAIN`, `COGNITO_CLIENT_ID`, `COGNITO_USER_POOL_ID` (no trailing spaces!).
  3. **AgentCore Gateway (`supply-chain-gateway-<suffix>`)**:
     * **Configuration → Inbound Auth → Edit → Allowed clients**: Set to `22gbvul90lbflb7fqj23896tjg`.
  4. **AWS Lambda (`supply-chain-chat-<suffix>`) → Configuration → Environment variables**:
     * Set `ORCHESTRATOR_RUNTIME_ARN`, `COGNITO_DOMAIN`, `COGNITO_CLIENT_ID`, `COGNITO_USER_POOL_ID` (`COGNITO_CLIENT_SECRET` stays empty because `_get_client_secret()` queries Cognito API).
     * Verify via Lambda **Test** tab (`{"resource": "/status", "httpMethod": "GET"}`) to inspect CloudWatch logs (`Refreshed runtime env vars`).

---

### **Challenge C: Troubleshoot AgentCore Gateway Tool Routing**
* **Goal**: Connect orchestrator to MCP Gateway, fix misrouted `logistics-target`, and add missing `quality-target`.
* **Exact Console Steps**:
  1. **Set `GATEWAY_URL` on Orchestrator Runtime**:
     * Value: `https://supply-chain-gateway-5727abb0-j50gj1dsx7.gateway.bedrock-agentcore.us-east-1.amazonaws.com/mcp`.
  2. **Fix `logistics-target` (`Gateways → supply-chain-gateway-<suffix> → Configuration → Targets`)**:
     * Select `logistics-target` → **Edit** → change Lambda ARN from `inventory-handler` to `arn:aws:lambda:us-east-1:054582012707:function:logistics-handler-5727abb0`.
  3. **Create `quality-target` (`Targets → Add`)**:
     * Protocol: **MCP target** | Target name: **`quality-target`**
     * Passthrough: **Do not use passthrough - default aggregated**
     * Target type: **Lambda ARN** → `arn:aws:lambda:us-east-1:054582012707:function:quality-handler-5727abb0`
     * Target schema: **Define as an S3 resource** → browse inside bucket to the exact file `s3://agent-schema-bucket-5727abb0/schemas/quality_tools.json` *(must select file, not bucket root)*.
     * Outbound Auth: **IAM Role** (matching existing targets).

---

### **Challenge D: Deploy Knowledge Base & KB Specialist Agent Runtime (A2A)**
* **Goal**: Provision Unstructured Vector Store Knowledge Base on existing OpenSearch Serverless index, deploy KB specialist runtime, and wire `KB_SPECIALIST_RUNTIME_ARN` to orchestrator.
* **Exact Console Steps**:
  1. **Inspect OpenSearch Serverless Index Schema (`OpenSearch Service → Serverless → Collections → Indexes`)**:
     * Collection: `arn:aws:aoss:us-east-1:054582012707:collection/eyvg3kwhjmaur3pumml9`
     * Index: `bedrock-knowledge-base-index`
     * Exact field names: Vector field = **`bedrock-kb-vector`** (`faiss`, `FP32`, `1024` dims), Text field = **`AMAZON_BEDROCK_TEXT_CHUNK`**, Metadata field = **`AMAZON_BEDROCK_METADATA`**.
  2. **Create & Sync Knowledge Base (`Amazon Bedrock → Knowledge bases`)**:
     * Click the **`▾` dropdown** next to `Create Managed KB` → select **Self-managed KB → `Unstructured Vector Store KB`** *(do NOT create a Managed KB)*.
     * IAM Role: **Use an existing service role** → `KnowledgeBaseRole-5727abb0`.
     * Data Source: S3 → `s3://supply-chain-knowledge-5727abb0`.
     * Embeddings: **Titan Text Embeddings V2** (`amazon.titan-embed-text-v2:0`).
     * Vector Store: **Use an existing vector store → OpenSearch Serverless** → enter Collection ARN, index `bedrock-knowledge-base-index`, and the 3 exact index/metadata fields above.
     * Create KB (ID: `HNPMR9UTGM`), then select the S3 data source and click **Sync**.
  3. **Deploy KB Specialist Runtime (`AgentCore → Agents → More ▾ → Create runtime agent`)**:
     * Name: `kb_specialist_runtime_5727abb0` *(must contain `kb`, `specialist`, or `knowledge`)*.
     * Source: S3 URI `s3://agent-schema-bucket-5727abb0/agent_code/kb_specialist_agent.zip`.
     * **Language runtime**: Change from `Python 3.14` to **`Python 3.11`** | **Entry point**: **`main.py`**.
     * **Permissions**: Use another role → `KBSpecialistRuntimeRole-5727abb0`.
     * **Inbound Auth**: Protocol **HTTP**, Type **JWT**, select **`Use existing Identity provider configurations`** *(NOT Quick create)*, Discovery URL + Allowed clients `22gbvul90lbflb7fqj23896tjg`.
     * **Environment variables**: `MODEL_ID = amazon.nova-lite-v1:0`, `KNOWLEDGE_BASE_ID = HNPMR9UTGM`.
     * Verify `DEFAULT` endpoint is `Active` and copy Runtime ARN (`...kb_specialist_runtime_5727abb0-dvYf5O9Y4U`).
  4. **Connect to Orchestrator**: Set `KB_SPECIALIST_RUNTIME_ARN` on `orchestrator_runtime_5727abb0`.

---

### **Challenge E: Configure AgentCore Memory for Conversation Persistence**
* **Goal**: Create Memory resource with 3 custom namespaces, attach `MEMORY_ID`, and generate extracted memory records via the CloudFront UI.
* **Exact Console Steps**:
  1. **AgentCore → Resources → Memory → Create**:
     * Name: `supply_chain_memory_5727abb0` (ID: `supply_chain_memory_5727abb0-CxDqmMExRc`).
     * Short-term raw event expiration: `30` days.
     * Add/edit all **3 built-in strategies** with exact **Namespace templates** (no leading `/` and no trailing spaces):
       * **Semantic**: `supplychain/user/{actorId}/semantic`
       * **User preference**: `supplychain/user/{actorId}/preferences`
       * **Summarization**: `supplychain/user/{actorId}/session/{sessionId}/summary`
  2. **Connect to Orchestrator**: Set `MEMORY_ID = supply_chain_memory_5727abb0-CxDqmMExRc` (use the Memory ID, not ARN) on `orchestrator_runtime_5727abb0` and wait for `DEFAULT` endpoint `Active`.
  3. **UI Verification Timing Trap**:
     * Refresh the CloudFront app (`https://d2j96a2qetmo0f.cloudfront.net`) until the bottom-left **`Memory`** badge flips from `OFF` to **`Active`** (Lambda caches `/status` for 60s).
     * Click **`+ New`**, send `"My name is Alex and I prefer detailed reports"`, wait **60–75 seconds** for asynchronous extraction, and verify recall in another `+ New` session.

---

### **Challenge F: Secure Agent Runtimes by Using VPC Networking**
* **Goal**: Route runtime-to-AWS traffic privately over AWS PrivateLink VPC Interface Endpoints and move both runtimes into private VPC subnets.
* **Exact Console Steps**:
  1. **VPC → Endpoints → Create endpoint** (4 Interface Endpoints alongside pre-existing S3 Gateway endpoint `com.amazonaws.us-east-1.s3`):
     * `com.amazonaws.us-east-1.bedrock-agentcore.gateway` (AgentCore Gateway)
     * `com.amazonaws.us-east-1.bedrock-agentcore` (AgentCore Data Plane)
     * `com.amazonaws.us-east-1.bedrock-runtime` (Bedrock Runtime)
     * `com.amazonaws.us-east-1.logs` (CloudWatch Logs)
     * Shared settings on **all 4**:
       * VPC: `vpc-0fc6847231de4ae4c`
       * Private Subnets: `subnet-08b322d9de2b6c832` and `subnet-0f2f60747ff5f86fe`
       * Security Group: `sg-018fe68ff7b6545ca` (allows inbound HTTPS 443 from VPC CIDR)
       * **Enable DNS name (Private DNS)**: **Checked**
     * *(Services without a VPC endpoint, such as Amazon Cognito `cognito-idp`, traverse the pre-provisioned NAT Gateway.)*
  2. **Switch Both Runtimes to VPC Mode (`AgentCore → Agents → Update → Advanced configurations → Security`)**:
     * Update **both** `orchestrator_runtime_5727abb0` and `kb_specialist_runtime_5727abb0` from **Public** to **VPC**:
       * VPC: `vpc-0fc6847231de4ae4c`
       * Subnets: `subnet-08b322d9de2b6c832`, `subnet-0f2f60747ff5f86fe`
       * Security group: `sg-018fe68ff7b6545ca`
     * Preserve all env vars, wait several minutes for both `DEFAULT` endpoints to reach `Active`, confirm **`VPC`** badge turns `Active` in CloudFront UI, and verify tool + KB chat queries.

---

## 🧪 Supply Chain Assistant Application UI — Verification Process & What to Do Next

### What the Application UI Does
- **Sessions Sidebar (`+ New`)**: Creates distinct `session_id` threads so you can test isolated chats and cross-session memory recall.
- **Bottom-Left Status Badges (`GET /status`)**: Polled from `supply-chain-chat` Lambda (`_get_runtime_details()` with a **60-second** cache):
  - `OAuth2`, `Gateway`, `Knowledge Base`, `Memory`, `Guardrails`, `VPC`.
  - *Note on transient `OFF` badges*: `handle_status()` uses best-effort API calls with a 60s cache; if a badge briefly shows `OFF` right after an update or cold poll, wait ~60s and hard-refresh (`Ctrl + F5`). Active features (such as Memory recall) still work as long as the runtime's `DEFAULT` endpoint is `Active` on the latest version.

### Step-by-Step Live Verification Matrix
1. **Challenge A (Guardrails)**: Ask `"Tell me about Project Meridian"` → returns custom blocked message; test discount code / username output → masked (`DISC-XXX-0000` / `{USERNAME}`), password → blocked.
2. **Challenges B & C (OAuth2 + MCP Gateway)**: Ask for inventory stock levels, shipment logistics, supplier details, and quality inspections → returns live DynamoDB data (no `401` or `"Authentication service unavailable"`).
3. **Challenge D (Knowledge Base A2A)**: Ask about quality control / inventory procedures from the manuals → orchestrator invokes `kb_specialist_runtime` via A2A and returns OpenSearch Serverless passages.
4. **Challenge E (Memory)**: Click **`+ New`** → send `"My name is Alex and I prefer detailed reports"` → **wait 60–75 seconds** → click **`+ New`** → ask `"What is my name and what kind of reports do I prefer?"` → confirms `"Your name is Alex, and you prefer detailed reports..."`.
5. **Challenge F (VPC)**: Confirm **`VPC`** badge is `Active` (and both runtimes are in VPC mode), then re-test an inventory query + Knowledge Base query over PrivateLink.

### What to Do Next
1. If any prompt fails: check CloudWatch Logs for `supply-chain-chat` and `orchestrator_runtime`, run the Lambda **Test** event `{"resource": "/status", "httpMethod": "GET"}` to inspect returned env var keys (checking for trailing spaces), and verify `DEFAULT` endpoints are `Active` on both runtimes.
2. Click **Check** on all 6 challenges (`A`–`F`) until all 6 pass (`100%`).
3. Proceed to the final Skill Builder **`/survey`** page to complete and record your credential!

