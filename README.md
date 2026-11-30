# Work IQ 开启与验证操作手册

> 本手册为脱敏发布版。租户、账号和租户内对象 ID 均使用占位示例；截图仅用于定位界面，不代表当前配置。

## 5 步执行路线

```text
第 1 步｜做好准备（定人定租户 → 按需 PIM 激活 → 查基础许可）
   │
   ▼
第 2 步｜搞定计费（首次开通或核对已有策略 → 查人/服务/订阅/限额告警）
   │
   ▼
第 3 步｜核对 MCP（找到 Work IQ MCP → 检查路径访问与写操作开关）
   │
   ▼
第 4 步｜打通 Entra（资源侧查/建服务主体 → 客户端侧查应用、分配与同意）
   │
   ▼
第 5 步｜实测验收（用业务账号运行 Work IQ CLI → 确认能查到测试邮件）
```

## 角色速查表

按最小权限分工执行；角色名以 Microsoft 当前文档及租户界面为准。

| 步骤 | 要做什么 | 谁来执行 |
|---|---|---|
| **第 1 步｜准备** | 确认租户目录、PIM 激活角色、查测试用户许可与邮箱 | Global Reader / Global Administrator；PIM 由管理员本人激活（无分配时由 Privileged Role Administrator 分配）；许可由 License / User Administrator 查看 |
| **第 2 步｜计费** | 开通或核对 Work IQ API 支出策略与预算 | 创建/激活/改计费方式：Global / Billing Administrator（另需 Azure 订阅权限）；编辑已有策略与限额：AI / License Administrator；只读查看：AI / Global Reader；预算负责人审批 |
| **第 3 步｜MCP 策略** | 核对 Work IQ MCP 条目与读写策略 | AI Administrator 或 Global Administrator（策略修改须先审批） |
| **第 4 步｜Entra 授权** | 查/建资源服务主体；查客户端应用、分配与同意 | 查服务主体：Global / Cloud Application Administrator 或 Global Reader（首次创建需 Global Administrator）；客户端同意委派权限：Cloud Application / AI / Application Administrator（仅涉及 Graph 应用程序权限时需 Privileged Role Administrator）；条件访问与日志：Conditional Access Administrator / Security Reader |
| **第 5 步｜实测验收** | 用 Work IQ CLI 查询测试邮件并核对结果 | 测试执行人（安装与记录）+ 业务测试用户本人（登录与查询） |

---

## 第 1 步｜准备工作

### 1.1 确认目标租户与测试账号

先填好本组织的实际参数（下表为示例，执行时替换）：

| 项目 | 示例值 |
|---|---|
| 租户名称 / 主域 | `Contoso` / `contoso.example` |
| 租户 ID | `<your-tenant-id>` |
| 管理员账号 | `admin@contoso.example` |
| 业务测试用户 | `tester@contoso.example` |

打开 `https://entra.microsoft.com` 登录管理员账号，核对右上角账号和当前目录与目标租户一致。

**界面核对：** 在 Entra 概览页的「基本信息」中核对租户名称、租户 ID 和主域。

### 1.2 按需用 PIM 激活管理员权限（已有权限可跳过）

如果当前账号已经直接持有步骤所需角色（Active），直接跳过本节。若为 **Eligible（合格）** 分配：

1. 进入 **Entra 管理中心 → 身份治理（ID Governance）→ Privileged Identity Management → 我的角色（My roles）→ Microsoft Entra roles → Eligible assignments**。
2. 找到所需最小权限角色（下例以 Global Administrator 演示），点击 **Activate**，按要求完成 MFA、理由、时长与审批，等到状态变为 **Active**。
3. 刷新 Entra 管理中心与 Microsoft 365 管理中心（必要时退出重登），确认权限已生效。

> 若账号既无 Active 也无 Eligible 分配，不能自助激活，须由 Privileged Role Administrator 或 Global Administrator 先行分配。

**界面核对：** 返回 PIM 的「我的角色」，确认所需角色处于 Active 状态。

### 1.3 确认测试用户基础许可（正常在用账号可跳过）

如果使用的是新建的测试账号，进入 Microsoft 365 管理中心（`https://admin.cloud.microsoft`）→ **Users → Active users → 业务测试用户 → Licenses and apps**：

- 确认测试涉及的基础 M365 服务已分配且启用（不限定 E3/E5，包含目标邮箱/文件/Teams 服务即可；不需要 Microsoft 365 Copilot 附加许可证）。[R2]
- 若尚未分配许可证，由 **License Administrator**、**User Administrator** 或 **Global Administrator** 完成许可证分配。

---

## 第 2 步｜开通并核对 Work IQ 计费

### 2.1 进入计费入口（首次开通 / 已有策略二选一）

登录 Microsoft 365 管理中心（`https://admin.cloud.microsoft`），进入 **Copilot → Cost management**：

- **情况 A｜首次开通（还没有策略）：**
  1. 点击 **Get started**，在弹窗中选择 **Billing method**（需具备对应 Azure 订阅权限），配置策略月度额度、每用户额度与告警接收人。
  2. 如果只想先做小范围试点，先点 **Customize setup configuration** 把适用范围缩到批准的安全组，并关闭 `Auto-apply new services`。
  3. 经预算负责人审批后点击 **Activate**，看到完成提示后进入 **Manage Configuration**。
- **情况 B｜已有支出策略：**  
  不需要重复激活，直接切到 **Configuration** 选项卡，进入下方 2.2 核对配置。

![首次激活计费策略后的完成提示](images/figure-03.png)

*图 3：首次激活计费策略后的完成提示*

### 2.2 逐项核对 4 个关键配置

在 **Configuration** 列表中打开适用策略（本例为 `All Users Policy`），按顺序核对以下 4 项并记录策略名与核对时间：

![Cost management 中的 Configuration 入口（局部）](images/figure-04.png)

*图 4：Cost management 中的 Configuration 入口（局部）*

**界面核对：** 在策略详情中分别查看覆盖范围、服务、计费方式、限额和告警。

1. **状态与覆盖人群（Status / Users and groups）：** 状态须为 `Enabled`；若只做试点，应设为 `Specific groups` 并由 Groups / User Administrator 先把测试用户加入批准的安全组。
2. **资金来源（Billing method）：** 确认计费方式有效且指向经批准的 Azure 订阅（本例 `Pay-as-you-go` + 示例订阅，切勿照抄）。

**界面核对：** 在 **Billing method** 中核对当前计费方式和关联订阅。

3. **服务勾选（Agents and services）：** 确认明确勾选了 **Work IQ API**（只勾其他 Copilot 服务不算）。同时核对 **Auto-apply new services**（示例中为 `On`，新服务会自动纳入计费，是否保留由预算负责人拍板）。

![Work IQ API 服务选项与自动纳入设置](images/figure-07.png)

*图 7：Work IQ API 服务选项与自动纳入设置*

4. **限额、告警与重叠策略（Spending limits / Alerts）：**[R3][R8]
   - **额度下限：** 每用户月度限额最低不少于 **2,000 credits/人/月**（若选 `No limit` 须有明确审批，不要把示例值当推荐设置）。
   - **超额与扣费规则：** 达到限额后用户当月剩余时间会暂停访问，次月 1 日重置；扣费始终**优先消耗预付费额度**（capacity packs / pre-purchase plans），用完才走 `Pay-as-you-go`。
   - **告警与重叠：** 核对告警阈值与接收人（触达阈值后每日发邮件直至重置或调高额度；示例中的 `Alerts Off` 不是建议值）；若测试用户同时落入多条策略，按官方优先级确认最终生效策略，并先记下预期扣费订阅，等第 5 步测完再核对实际账单。

![月度限额、用户限额与告警选项](images/figure-08.png)

*图 8：月度限额、用户限额与告警选项*

---

## 第 3 步｜检查 MCP 服务入口与读写策略


### 3.1 定位 Work IQ MCP 并核对地址

进入 **Microsoft 365 管理中心 → Agents → Tools → MCP servers**，搜索 `Work IQ`，点开名称正好为 **Work IQ MCP** 的条目（不要选成某个单项服务专用的 Work IQ MCP Server）。

在 **Overview** 核对两项：
- **发布者：** `Microsoft Corporation`
- **Server URL：** `https://workiq.svc.cloud.microsoft/mcp`

> 状态显示 `Available` 只说明注册表里可用，不代表用户已经能调通数据。

![MCP servers 列表中的 Work IQ MCP](images/figure-09.png)

*图 9：MCP servers 列表中的 Work IQ MCP*

![核对发布者与 MCP 服务地址](images/figure-10.png)

*图 10：核对发布者与 MCP 服务地址*

### 3.2 检查路径访问与写操作开关

切到 **Work IQ MCP → Policies**：

- **如果页面提示只读：** 先确认已激活 AI Administrator 或 Global Administrator，刷新页面即可恢复可编辑，无需重复赋权。

![策略页的只读访问提示](images/figure-11.png)

*图 11：策略页的只读访问提示*

- **核对读写规则：**
  1. 确认测试需要的 **Path Access** 路径已 `Enabled`。
  2. 往下翻单独检查**写操作开关**：只读试点应保持写操作关闭（留证时单独确认写操作状态）。
  3. 任何策略修改须先审批；保存后生效传播**最长可能需要 24 小时**，不能靠刷新页面就以为生效。[R4]

![Path Access 设置入口（局部）](images/figure-12.png)

*图 12：Path Access 设置入口（局部）*

---

## 第 4 步｜打通 Entra 身份与应用授权

### 4.1 资源侧：确认（或创建）Work IQ 资源服务主体

>  `fdcc1f02-fc51-4226-8753-f668596af7f7` 是**微软官方第一方应用「Work IQ」的全球统一固定 `appId`**，所有租户都相同，每个租户需单独实例化一次它对应的**服务主体（Service Principal）**，并生成本租户专属的对象 `id`（每个租户不同），客户端才能向 Work IQ 请求 Token。[R1]

打开本地浏览器的 **Graph Explorer**（`https://developer.microsoft.com/graph/graph-explorer`；注：它只用自己的会话，不会影响后续 CLI / MCP 登录的账号）：

1. **先确认没登错租户和账号：** 用目标租户管理员登录，以 `GET` / `v1.0`（Body 留空）运行：

```text
https://graph.microsoft.com/v1.0/me?$select=displayName,userPrincipalName
```

确认返回 `200 OK` 且 `userPrincipalName` 与第 1 步记录的管理员完全一致（别只看状态码或显示名）。

**界面核对：** 在 **Response preview** 中核对 `userPrincipalName`，不要只看 HTTP 状态码。

2. **再查本租户是否已有 Work IQ 资源服务主体：** 保持会话，以 `GET` / `v1.0` 运行（首次按最小权限同意只读权限）[R9]：

```text
https://graph.microsoft.com/v1.0/servicePrincipals?$filter=appId%20eq%20%27fdcc1f02-fc51-4226-8753-f668596af7f7%27&$select=id,appId,displayName
```

**界面核对：** 在 **Response preview → value** 中核对 `appId` 和 `displayName`；返回的 `id` 是本租户内的对象 ID。

| 核对字段 | 示例实测值 |
|---|---|
| `displayName` | `Work IQ` |
| `appId`（微软全球统一固定 ID） | `fdcc1f02-fc51-4226-8753-f668596af7f7` |
| `id`（本租户专属对象 ID，每个租户不同） | `<your-work-iq-service-principal-object-id>` |

- **查到了：** 资源侧已就绪，直接进入 4.2（注意：服务主体存在不等于客户端已获同意）。
- **请求报错：** 先查 Graph Explorer 权限与登录状态，不要把没权限误判成服务主体不存在。
- **返回 200 但 `value` 为空（本租户尚未创建）：** 复核目录无误后，由 **Global Administrator** 按以下两种方式二选一执行一次性创建，完成后再用上面的 `GET` 查询复核：[R1]

  - **方式 1｜Graph Explorer（浏览器操作）：**
    1. 将请求方法改为 `POST`，URL 填 `https://graph.microsoft.com/v1.0/servicePrincipals`。
    2. 点击 **Modify permissions**，勾选并同意 `Application.ReadWrite.All`（仅作用于当前 Graph Explorer 会话，不改变租户全局权限）。
    3. 在 **Request body** 填入以下 JSON 并点击 **Run query**；返回 **`201 Created`** 即创建成功（若报 Conflict 说明已存在）：

    ```json
    {
      "appId": "fdcc1f02-fc51-4226-8753-f668596af7f7"
    }
    ```

  - **方式 2｜Azure CLI（一条命令）：**

    ```bash
    az ad sp create --id fdcc1f02-fc51-4226-8753-f668596af7f7
    ```

### 4.2 客户端侧：核对企业应用、用户分配与管理员同意

1. **找到正确的企业应用。** 在 **Entra 管理中心 → Entra ID → 企业应用程序（Enterprise apps）→ 所有应用程序（All applications）**，按实际客户端的 **Application ID** 搜索。官方 Work IQ CLI 和托管 `workiq` 插件公开的客户端 ID 为 `ba081686-5d24-4bc6-a0d6-d034ecffed87`，通常显示为 **Work IQ CLI**。如果用的是其他客户端，以其配置或登录日志中的 ID 为准。[R7]

   **界面核对：** 在企业应用的「属性」页核对应用程序 ID，不要与租户内的对象 ID 混淆。

2. **确认业务测试用户能否登录。** 在 **属性（Properties）** 中，确认 **已为用户启用登录（Enabled for users to sign-in）** 为 **是**，再查看 **需要分配吗？（Assignment required?）**：
   - **否：** 不需要提前分配用户。即使 **用户和组（Users and groups）** 只显示 System Administrator，也不代表只有管理员能登录。这个列表显示的是应用分配，不是登录记录。
   - **是：** 检查测试用户是否已直接分配，或是否属于已分配且受支持的组。若未分配，由有权限的管理员通过 **添加用户/组** 补齐；否则登录可能报 `AADSTS50105`。如果按钮是灰色，先确认当前会话是否有权修改分配；若角色刚通过 PIM 激活，刷新页面后再试。

   **无需分配不等于一定能用。** 登录失败先查 Entra 登录日志和条件访问；能登录但查不到数据，则继续检查下方的权限同意，以及计费和数据访问权限。

3. **确认客户端已获授权。** 打开 **安全性 → 权限（Security → Permissions）**，核对实际客户端对 Work IQ 资源所需的委派权限 `WorkIQAgent.Ask` 是否已获同意：

   ```text
   api://workiq.svc.cloud.microsoft/WorkIQAgent.Ask
   ```

   如果尚未获得所需的管理员同意，先由有权限的管理员审查应用申请的全部权限，再选择 **授予管理员同意（Grant admin consent）**。委派权限和 Microsoft Graph **应用程序权限**的同意角色要求不同，按实际申请的权限核对，不要为排障扩大授权。[R6]

   ![WorkIQAgent.Ask 委派权限记录（局部）](images/figure-16.png)

   *图 16：WorkIQAgent.Ask 委派权限记录（局部）*

---

## 第 5 步｜用 Work IQ CLI 查询测试邮件

计费和测试获批后，确认业务测试用户的邮箱已可用，并准备一封该用户有权查看的测试邮件。这个步骤只验收本地 CLI，不代表 MCP 客户端也已通过。

1. **安装 CLI 并确认本机支持的参数。** 本地 CLI 需要 Node.js 18+。已安装的用户可跳过第一条命令。[R7]

   ```powershell
   npm install -g @microsoft/workiq@latest
   workiq version
   workiq --help
   ```

2. **用业务账号发起查询。** 如果客户端提示需要接受 EULA，由有权代表组织的人员确认后运行 `workiq accept-eula`。以下是支持 `--account` 和诊断参数的版本示例；将邮箱替换为实际测试用户，并以 `workiq ask --help` 显示的参数为准。

   ```powershell
   workiq ask --account "tester@contoso.example" -q "我有哪些邮件" --verbose --log-level Information
   ```

   如果弹出浏览器登录，用**业务测试用户本人**的账号登录，确认选对租户，不要用管理员账号代测。

3. **用测试邮件核对结果。** 响应无登录、权限或计费错误，且返回内容能与已知测试邮件对上，例如邮件主题和发件人，才算通过。登录成功或命令退出码为 `0` 都不算通过。若只返回宽泛摘要，可在问题中指定测试邮件的主题再核对。

   **界面核对：** 验收记录只保留是否命中测试邮件和脱敏后的错误摘要，不附邮箱查询原始输出。

---

## 官方参考资料

以下链接于 2026-11-30 核对；界面和参数可能随版本变化，执行前请查阅最新官方文档。

- [R1] **Enable your tenant for Work IQ**（一次性资源服务主体预配）  
  <https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/enable-work-iq>
- [R2] **Work IQ overview**（API 访问、许可与使用量计费）  
  <https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/>
- [R3] **Set up usage-based billing for Copilot Credits**（角色、激活、范围、限额与告警）  
  <https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-copilot-credits-setup>
- [R4] **Policy governance for Work IQ MCP**（工具注册表、策略边界与 24 小时传播）  
  <https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/mcp/policy-governance-mcp>
- [R5] **Migrate agentic retrieval workflows to Work IQ MCP**（`WorkIQAgent.Ask`、计费与 `tools/list` 验收）  
  <https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/mcp/migrate-retrieval-api>
- [R6] **Grant tenant-wide admin consent to an application**（同意角色、入口与用户分配边界）  
  <https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/grant-admin-consent>
- [R7] **Microsoft Work IQ 官方仓库、管理员启用指南与 CLI 文档**（安装方式、OAuth 客户端 ID 与排障脚本）  
  <https://github.com/microsoft/work-iq>  
  <https://github.com/microsoft/work-iq/blob/main/ADMIN-INSTRUCTIONS.md>  
  <https://github.com/microsoft/work-iq/blob/main/plugins/workiq/.mcp.json>  
  <https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/work-iq/cli>
- [R8] **Managing AI experiences enabled by usage-based billing**（安全组范围与重叠策略优先级）  
  <https://learn.microsoft.com/en-us/copilot/implement/usage-based-billing-manage-copilot-credits>
- [R9] **Microsoft Graph REST API**（服务主体与委派同意关系查询、最小权限）  
  <https://learn.microsoft.com/en-us/graph/api/serviceprincipal-list?view=graph-rest-1.0>  
  <https://learn.microsoft.com/en-us/graph/api/oauth2permissiongrant-list?view=graph-rest-1.0>
