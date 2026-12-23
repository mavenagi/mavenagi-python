# Reference
## Actions
<details><summary><code>client.actions.<a href="src/mavenagi/actions/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `POST /v1/capabilities/search`, which searches every kind of capability
at once. It returns the fields every capability shares rather than the whole Action;
fetch one by its kind and reference ID for the rest.

Pagination is limited to the first 10,000 matching actions: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.actions.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[ActionField]` 
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[ActionFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.actions.<a href="src/mavenagi/actions/client.py">create_or_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an action or create it if it doesn't exist

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase, Precondition_Group

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.actions.create_or_update(
    action_id=EntityIdBase(
        reference_id="get-balance",
    ),
    name="Get the user's balance",
    description="This action calls an API to get the user's current balance.",
    user_interaction_required=False,
    user_form_parameters=[],
    precondition=Precondition_Group(
        operator="AND",
        preconditions=[
            {"preconditionType": "user", "key": "userKey"},
            {"preconditionType": "user", "key": "userKey2"},
        ],
    ),
    language="en",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**action_id:** `EntityIdBase` — ID that uniquely identifies this action
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The name of the action. This is displayed to the end user as part of forms when user interaction is required. It is also used to help Maven decide if the action is relevant to a conversation.
    
</dd>
</dl>

<dl>
<dd>

**description:** `str` — The description of the action. Must be no more than 4096 characters. This helps Maven decide if the action is relevant to a conversation and is not displayed directly to the end user. Descriptions are used by the LLM.
    
</dd>
</dl>

<dl>
<dd>

**user_interaction_required:** `bool` — Whether the action requires user interaction to execute. If false, and all of the required action parameters are known, the LLM may call the action automatically. If true, an conversations ask call will return a BotActionFormResponse which must be submitted by an API caller. API callers must display a button with the buttonName label to confirm the user's intent. Shown in Agent Designer as "User Confirmation".
    
</dd>
</dl>

<dl>
<dd>

**user_form_parameters:** `typing.Sequence[ActionParameter]` — The parameters that the action uses as input. An action will only be executed when all of the required parameters are provided. During execution, actions all have access to the full Conversation and User objects. Parameter values may be inferred from the user's conversation by the LLM.
    
</dd>
</dl>

<dl>
<dd>

**function_binding:** `typing.Optional[FunctionVersionBinding]` 

The Function version to bind this action to. A bound action runs exactly this version.
Omitting it keeps the action's existing binding.

Bind a Function only to a action that your own app created, for example through Agent
Designer or the Maven MCP server. An installed app registers its actions again on every
install and update, which replaces what it set, so a action it owns can stop matching the
Function. To run new code in place of such a action, create a new action owned by your app
and bind that. The Function itself can belong to any app.

Binding doesn't make the agent use the action. In an agent whose `migrations.charterMode`
is true, the default for agents created through `agents.create`, it runs only once a live
Charter lists it in `references.actionIds`, like any action.
    
</dd>
</dl>

<dl>
<dd>

**button_name:** `typing.Optional[str]` — When user interaction is required, the name of the button that is shown to the end user to confirm execution of the action. Defaults to "Submit" if not supplied.
    
</dd>
</dl>

<dl>
<dd>

**precondition:** `typing.Optional[Precondition]` 

Deprecated. Superseded by charters, which determine when knowledge bases and actions apply. Has no effect for agents using charters.

The preconditions that must be met for an action to be relevant to a conversation.
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[str]` — The ISO 639-1 code for the language used in all fields of this action. Will be derived using the description's text if not specified.
    
</dd>
</dl>

<dl>
<dd>

**side_effects:** `typing.Optional[SideEffects]` 

Whether executing this action causes side effects. Absent means the action has never
declared either way.

This value is informational only. It does not yet affect action execution.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.actions.<a href="src/mavenagi/actions/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `GET /v1/capabilities/ACTION/{referenceId}`, which returns this same
object for an action and the equivalent for every other kind of capability.

Get an action by its supplied ID

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.actions.get(
    action_reference_id="get-balance",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**action_reference_id:** `str` — The reference ID of the action to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the action to get. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.actions.<a href="src/mavenagi/actions/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable action fields

The `appId` field can be provided to update an action owned by a different app.
All other fields will overwrite the existing value on the action only if provided.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityId

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.actions.patch(
    action_reference_id="get-balance",
    instructions="Use this action when the user asks about their account balance or remaining credits.",
    llm_inclusion_status="WHEN_RELEVANT",
    segment_id=EntityId(
        reference_id="premium-users",
        app_id="my-billing-system",
        organization_id="acme",
        agent_id="support",
        type="SEGMENT",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**action_reference_id:** `str` — The reference ID of the action to patch.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the action to patch. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**user_interaction_required:** `typing.Optional[bool]` 

Whether the action requires user interaction to execute. An action with a `FILE`
parameter must require it. Only an action bound to a Function, after this request,
takes it; for any other action the request fails with a 400, because the app that
registered the action sets this value again on every install and update.
    
</dd>
</dl>

<dl>
<dd>

**instructions:** `typing.Optional[str]` — The instructions given to the LLM when determining whether to execute the action. At most 4,096 characters.
    
</dd>
</dl>

<dl>
<dd>

**llm_inclusion_status:** `typing.Optional[LlmInclusionStatus]` 

Determines whether the action is sent to the LLM as part of a conversation.

For agents using charters, `ALWAYS` and `WHEN_RELEVANT` do the same thing: the action is available when a matched charter references it. `NEVER` still makes it unavailable.
    
</dd>
</dl>

<dl>
<dd>

**segment_id:** `typing.Optional[EntityId]` 

Deprecated. Superseded by charters, which determine when knowledge bases and actions apply. Has no effect for agents using charters.

The ID of the segment that must be matched for the action to be relevant to a conversation.
A null value will remove the segment from the action, it will be available on all conversations.
    
</dd>
</dl>

<dl>
<dd>

**side_effects:** `typing.Optional[SideEffects]` 

Whether executing this action causes side effects.
A null value clears it back to undeclared.
    
</dd>
</dl>

<dl>
<dd>

**function_binding:** `typing.Optional[FunctionVersionBinding]` 

The Function version to bind this action to. A null value unbinds it, so the app's
own handler runs it again.

Bind a Function only to a action that your own app created, for example through Agent
Designer or the Maven MCP server. An installed app registers its actions again on every
install and update, which replaces what it set, so a action it owns can stop matching the
Function. To run new code in place of such a action, create a new action owned by your app
and bind that. The Function itself can belong to any app.

Binding doesn't make the agent use the action. In an agent whose `migrations.charterMode`
is true, the default for agents created through `agents.create`, it runs only once a live
Charter lists it in `references.actionIds`, like any action.
    
</dd>
</dl>

<dl>
<dd>

**user_form_parameters:** `typing.Optional[typing.Sequence[ActionParameter]]` 

The parameters the action collects. A bound action's parameters must match its
Function version's exactly, so moving to a version that declares different
parameters sends them with `functionBinding` in the same request.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.actions.<a href="src/mavenagi/actions/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `DELETE /v1/capabilities/ACTION/{referenceId}`, which deletes any kind of
capability the same way.

Delete an action

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.actions.delete(
    action_reference_id="get-balance",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**action_reference_id:** `str` — The reference ID of the action to unregister. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AgentVariants
<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">create_or_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new agent variant, optionally based on an existing variant, or updates it if it already exists.

Fork one working variant for each change. Before you fork, search for a variant with no traffic that already holds the change, and stage edits there.

If a baseVariantId is provided, the new variant is forked from the specified base variant: it shares the base's configuration and starts with an empty working set. A variant's base is fixed when it is created: an update must pass the same baseVariantId (or omit it, if the variant has no base), and is otherwise rejected.

Updating an existing agent variant sets its title and description, clearing the description if the request omits it, and leaves its status unchanged. Updating a deleted one resurrects it in place as an ACTIVE variant, keeping its original ID, creation metadata, and configuration. Creating or resurrecting a variant needs an ACTIVE base (reason `VARIANT_NOT_ACTIVE` otherwise), so resurrect a deleted base variant before its children. Updating an existing variant doesn't, so a retried create still succeeds after its base is archived.

Creating or resurrecting a variant is rejected with reason `VARIANT_LIMIT_REACHED` while the agent is at its limit of ACTIVE variants (25 by default; the error message gives the agent's limit). Archived and deleted variants don't count, so archive one to make room. Updating an existing ACTIVE variant isn't limited.

The response includes the details of the created or updated agent variant.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase, EntityIdWithoutAgent

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.create_or_update(
    base_variant_id=EntityIdWithoutAgent(
        reference_id="variant_456",
        app_id="zendesk",
        type="AGENT_VARIANT",
    ),
    variant_id=EntityIdBase(
        reference_id="variant_789",
    ),
    title="Support agent Working 2",
    description="",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variant_id:** `EntityIdBase` — A reference ID for the agent variant to be created or updated.
    
</dd>
</dl>

<dl>
<dd>

**title:** `str` — The agent variant's title. Must not be blank.
    
</dd>
</dl>

<dl>
<dd>

**base_variant_id:** `typing.Optional[EntityIdWithoutAgent]` — ID that uniquely identifies an optional base agent variant to fork from. If empty, a new variant is created.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — The agent variant's description. Omit for none. On an update, omitting it clears the stored description.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">list</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all agent variants for an agent

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.list(
    page=0,
    size=20,
    sort_desc=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search an agent's variants, most recently updated first by default. A variant must match every filter given; omitting `filter` returns every ACTIVE variant.

Each result carries the variant's traffic in the agent's latest traffic configuration revision and the number of edits staged in its working set.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.agent_variants import AgentVariantFilter

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.search(
    filter=AgentVariantFilter(
        live=True,
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[AgentVariantSortField]` — The field to sort by. Defaults to UpdatedAt, and `sortDesc` to true.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[AgentVariantFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve the details of a specific agent variant by its ID

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.get(
    variant_reference_id="variantReferenceId_123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variant_reference_id:** `str` — The referenceId of the agent variant to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the agent variant to get. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a specific agent variant's metadata, such as description or status. The request body can include any of the updatable fields.

A deleted variant can't be patched (reason `VARIANT_NOT_ACTIVE`). Bring it back with createOrUpdate instead, which resurrects it (its base, if it has one, must be ACTIVE).

Setting an archived variant's status back to ACTIVE is rejected with reason `VARIANT_LIMIT_REACHED` while the agent is at its limit of ACTIVE variants.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.patch(
    variant_reference_id="variantReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variant_reference_id:** `str` — The referenceId of the agent variant to patch.
    
</dd>
</dl>

<dl>
<dd>

**title:** `typing.Optional[str]` — A new title for the agent variant. Omit to leave it unchanged. It can't be blank, and it can't be removed.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — An optional description for the agent variant. Can be set to null to remove.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[AgentVariantStatus]` — The new status of the agent variant, ACTIVE or INACTIVE. INACTIVE archives the variant ("Archived" in Agent Designer), and ACTIVE unarchives it. A variant with live traffic can't be archived (reason `CANNOT_ARCHIVE_LIVE_VARIANT`), so move its traffic first. DELETED is rejected; use delete instead.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the agent variant field to patch. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">update_traffic_config</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds a new traffic configuration revision for the agent in the request context. Traffic
configuration is agent-wide: each rule names the variant it routes to, and the rules
together define how the agent's live traffic is split across its variants.

Revisions are never overwritten in place: each call inserts a new revision as the successor to the agent's current one. `expectedRevisionSequence` is required once a revision already exists and acts as a compare-and-swap guard -- it must match the agent's current revision sequence or the call is rejected, ensuring only one caller's update is accepted as the successor to the revision it actually observed.

Every rule's variant must be ACTIVE and have no staged edits in its working set (`VARIANT_HAS_STAGED_EDITS`), even at 0%. The rules must route all of the agent's traffic: their percentages sum to 100, so an empty list is rejected. A revision holds only the split; there is no production or default variant, and a read or write that names no variant is rejected while its entity type is versioned (`VARIANT_REQUIRED`).

Traffic can be changed only while at least one entity type is versioned for the agent (see the agent's `migrations.versionedEntityTypes`). Otherwise the call is rejected with 501.

Shown in Agent Designer as "Traffic Control".

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.agent_variants import TrafficRule
from mavenagi.commons import EntityId

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.update_traffic_config(
    rules=[
        TrafficRule(
            variant_id=EntityId(
                organization_id="organizationId",
                agent_id="agentId",
                type="AGENT",
                app_id="appId",
                reference_id="x",
            ),
            percentage=1.1,
            condition="condition",
        ),
        TrafficRule(
            variant_id=EntityId(
                organization_id="organizationId",
                agent_id="agentId",
                type="AGENT",
                app_id="appId",
                reference_id="x",
            ),
            percentage=1.1,
            condition="condition",
        ),
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**rules:** `typing.Sequence[TrafficRule]` — The list of traffic rules to define how traffic is routed to the agent variant.
    
</dd>
</dl>

<dl>
<dd>

**expected_revision_sequence:** `typing.Optional[int]` — The revision sequence number the caller last observed. Required once a traffic configuration already exists for the agent; acts as a compare-and-swap guard so a stale caller can't blindly overwrite a revision it never observed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">get_traffic_config</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a specific traffic configuration revision of the agent in the request context.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.get_traffic_config(
    traffic_config_reference_id="trafficConfigReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**traffic_config_reference_id:** `str` — The unique identifier of the traffic configuration to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**traffic_config_app_id:** `typing.Optional[str]` — The App ID of the traffic configuration to retrieve. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">get_active_traffic_config</a>()</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the traffic configuration currently routing live traffic for the agent in the request context.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.get_active_traffic_config()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">list_traffic_configs</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List the traffic configuration revisions of the agent in the request context, newest first by default.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.list_traffic_configs()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending (newest revision first), defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">list_edits</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all working set edits associated with a specific agent variant. Intelligent field and charter edits are paged in `data`; the versioned agent settings staged are in `agentSettingEdits`, outside the page.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.list_edits(
    variant_reference_id="variantReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variant_reference_id:** `str` — The referenceId of the agent variant to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the agent variant to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**entity_type:** `typing.Optional[EntityType]` — List only the staged edits of this entity type, `INTELLIGENT_FIELD` or `CHARTER`; any other type is rejected with a 400. Paging and totals then count only that type, and `agentSettingEdits` is absent. If not provided, edits of every type are listed together.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">get_entity_edit</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the edit staged for one entity in an agent variant's working set. A 404 means nothing is staged for it. `entityId.type` must be `INTELLIGENT_FIELD` or `CHARTER`; any other type is rejected with a 400. A versioned agent setting's staged edit is read with `getSettingEdit`.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdWithoutAgent

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.get_entity_edit(
    variant_reference_id="variantReferenceId",
    entity_id=EntityIdWithoutAgent(
        type="AGENT",
        app_id="appId",
        reference_id="x",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variant_reference_id:** `str` — The referenceId of the agent variant.
    
</dd>
</dl>

<dl>
<dd>

**entity_id:** `EntityIdWithoutAgent` — The entity whose staged edit to get.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the agent variant. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">get_setting_edit</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the edit staged for one versioned agent setting in an agent variant's working set, the `getEntityEdit` counterpart for settings. A 404 means nothing is staged for it.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.get_setting_edit(
    variant_reference_id="variantReferenceId",
    setting="SYSTEM_FALLBACK_MESSAGE",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variant_reference_id:** `str` — The referenceId of the agent variant.
    
</dd>
</dl>

<dl>
<dd>

**setting:** `AgentSettingName` — The setting whose staged edit to get.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the agent variant. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">diff_working_set</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Shows what committing an agent variant's working set would change. For each intelligent field that would change, returns one `IntelligentFieldDiff`, and for each charter one `CharterDiff`: `before` is it as the variant's snapshot has it, and `after` is it once the staged edits are applied. Each list is ordered as `compare` orders it. `agentSettings` holds the versioned agent settings the same way, and is absent when the working set changes none.

A field or charter the working set deletes is `deleted`. One created and deleted within the same working set doesn't appear.

To read one entity's staged edit, use `getEntityEdit`, or `getSettingEdit` for a versioned agent setting.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.diff_working_set(
    variant_reference_id="variantReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variant_reference_id:** `str` — The referenceId of the agent variant whose working set to diff.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the agent variant. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">discard_edits</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Discards every edit staged in an agent variant's working set, returning the variant to its
committed configuration. Unrecoverable: the discarded edits are gone.

Succeeds with the variant unchanged when the working set is already empty. Published
versions of the affected entities are untouched -- only the staged edits are removed.

Pass `expectedWorkingSetRevision` to discard only what you last read: if an edit was staged
since, the request fails with reason `STALE_WORKING_SET` and nothing is discarded. An
empty working set succeeds whatever revision is passed, so resending a discard is safe.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.discard_edits(
    variant_reference_id="variantReferenceId_123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variant_reference_id:** `str` — The referenceId of the agent variant whose working set should be discarded.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the agent variant to discard edits for. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**expected_working_set_revision:** `typing.Optional[int]` — The variant's `workingSetRevision` as last read. If given and the working set has changed since, the request is rejected with reason `STALE_WORKING_SET`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an agent variant, and every variant forked from it. A deleted variant is marked DELETED, not erased: `createOrUpdate` with the same ID resurrects it with its configuration. Rejected while the variant has live traffic (reason `CANNOT_ARCHIVE_LIVE_VARIANT`) or while any variant forked from it is ACTIVE.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.delete(
    variant_reference_id="variantReferenceId_123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variant_reference_id:** `str` — The referenceId of the agent variant to delete.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the agent variant field to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">commit</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Commits the source variant's staged edits: creates a new agent variant, named by `newVariantId`, whose configuration is the source's plus the edits staged in its working set. The source keeps its own configuration. The response describes the new variant.

The new variant's base is the source's base, even if that base has since been archived, so it takes the source's place next to the same variants. Its `committedFromVariantId` names the source. It's created in the calling app. By default the source's working set is cleared; pass `clearWorkingSet: false` to keep it.

Pass `archiveSource: true` to replace the source: the source is archived in the same transaction that creates the new variant, so either both happen or neither does. The source then no longer counts toward the agent's limit of ACTIVE variants, so a replace succeeds at the limit.

To test staged edits, commit with `archiveSource: true` and test the new variant. It has no traffic, so you can stage fixes on it and commit again. Each round then replaces the variant instead of adding one.

Mint a new `newVariantId` for each commit. A request naming a variant that already exists, deleted ones included, is rejected, so a resend after a lost response fails with `VARIANT_ALREADY_EXISTS`: read the variant by `newVariantId` to see what the first attempt committed.

Rejections:
- `VARIANT_NOT_ACTIVE`: the source is archived or deleted.
- `STALE_WORKING_SET`: `expectedWorkingSetRevision` isn't the source's current `workingSetRevision`. Re-read the working set and retry.
- `WORKING_SET_HAS_UNVERSIONED_EDITS`: the working set holds edits of an entity type or agent setting that isn't versioned for the agent now. This can only happen after Maven turns versioning off for the agent; contact Maven support.
- `NOTHING_TO_COMMIT`: the staged edits don't change the source's configuration.
- `VARIANT_ALREADY_EXISTS`: a variant named `newVariantId` already exists.
- `CANNOT_ARCHIVE_LIVE_VARIANT`: `archiveSource` is true and the source has live traffic, so it can't be archived. Move its traffic elsewhere, or commit without `archiveSource`.
- `VARIANT_LIMIT_REACHED`: the agent is at its limit of ACTIVE variants (25 by default; the error message gives the agent's limit), and the new variant would exceed it. A commit with `archiveSource: true` doesn't add one, so it isn't refused at the limit. Otherwise, archive or delete a variant, then retry.

`archiveSource: true` can't be combined with `clearWorkingSet: false` (a 400 with no reason), since the kept edits would be left on an archived variant.

Shown in Agent Designer as "Publish".

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.commit(
    variant_reference_id="variantReferenceId",
    new_variant_id=EntityIdBase(
        reference_id="x",
    ),
    expected_working_set_revision=1000000,
    title="title",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**variant_reference_id:** `str` — The referenceId of the agent variant whose staged edits to commit.
    
</dd>
</dl>

<dl>
<dd>

**new_variant_id:** `EntityIdBase` — The reference ID for the new variant, minted by the caller. Must not name an existing variant. Up to 64 characters of a-z, A-Z, 0-9, underscores and dashes, as for createOrUpdate.
    
</dd>
</dl>

<dl>
<dd>

**expected_working_set_revision:** `int` — The source's `workingSetRevision` as last read, from the variant or its working set. If edits were staged since, the request is rejected with reason `STALE_WORKING_SET`. Must be at least 1, since staging an edit advances the revision.
    
</dd>
</dl>

<dl>
<dd>

**title:** `str` — The new variant's title. Must not be blank.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the agent variant to commit. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — The new variant's description, e.g. release notes. Omit for none.
    
</dd>
</dl>

<dl>
<dd>

**clear_working_set:** `typing.Optional[bool]` — Whether to clear the source's working set. Defaults to true. Set false to commit a clean copy, e.g. for a simulator, while the user keeps editing the source. This adds a variant, so archive the copy when its test is complete.
    
</dd>
</dl>

<dl>
<dd>

**archive_source:** `typing.Optional[bool]` — Whether to archive the source in the same transaction, so the new variant replaces it. Defaults to false. Rejected with reason `CANNOT_ARCHIVE_LIVE_VARIANT` if the source has live traffic. Can't be combined with `clearWorkingSet: false` (a 400), since the kept edits would be left on an archived variant.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agent_variants.<a href="src/mavenagi/agent_variants/client.py">compare</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Compares the intelligent fields, charters and versioned agent settings in two variants' snapshots: what changed going from `fromVariantId`, the baseline, to `toVariantId`, as `git diff <from> <to>` reads. So comparing from a variant's `baseVariantId` to the variant shows what the variant changed. Staged edits aren't included; diff those with `diffWorkingSet`.

Each field that differs is one `IntelligentFieldDiff`, and each charter one `CharterDiff`, oldest change first: `before` is it as `fromVariantId` has it and `after` as `toVariantId` has it. `agentSettings` holds every versioned agent setting on each side when any differs, and is absent when none does. A field or charter at a DELETED version counts as absent, so one deleted in `toVariantId` is `deleted`.

`entityId` narrows the differences to one intelligent field or charter, and `setting` to one versioned agent setting; naming both is rejected with a 400.

Either variant can be archived or deleted. Comparing a variant with itself returns no differences.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdWithoutAgent

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agent_variants.compare(
    from_variant_id=EntityIdWithoutAgent(
        reference_id="variant_123",
        app_id="zendesk",
        type="AGENT_VARIANT",
    ),
    to_variant_id=EntityIdWithoutAgent(
        reference_id="variant_456",
        app_id="zendesk",
        type="AGENT_VARIANT",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**from_variant_id:** `EntityIdWithoutAgent` — The variant to compare from, the baseline. Each difference's `before` is the field as this variant has it.
    
</dd>
</dl>

<dl>
<dd>

**to_variant_id:** `EntityIdWithoutAgent` — The variant to compare to. Each difference's `after` is the field as this variant has it.
    
</dd>
</dl>

<dl>
<dd>

**entity_id:** `typing.Optional[EntityIdWithoutAgent]` — The unique identifier of an entity to filter the differences for, so `agentSettings` is absent. Can't be combined with `setting`. If neither is provided, all differences will be returned.
    
</dd>
</dl>

<dl>
<dd>

**setting:** `typing.Optional[AgentSettingName]` — The one versioned agent setting to filter the differences for, so `intelligentFields` and `charters` are empty. Can't be combined with `entityId`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Agents
<details><summary><code>client.agents.<a href="src/mavenagi/agents/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for agents across all organizations.

Only Maven staff hold this permission.

<Note>**Required permission:** `read:all-organizations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agents.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[AgentField]` 
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[AgentFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/mavenagi/agents/client.py">list</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists all agents for an organization

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agents.list(
    organization_reference_id="organizationReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_reference_id:** `str` — The ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/mavenagi/agents/client.py">create</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new agent

<Note>**Required permission:** `create:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agents.create(
    organization_reference_id="organizationReferenceId",
    agent_reference_id="agentReferenceId",
    name="name",
    environment="DEMO",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_reference_id:** `str` — The ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**agent_reference_id:** `str` — The ID of the agent.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The name of the agent.
    
</dd>
</dl>

<dl>
<dd>

**environment:** `AgentEnvironment` — The environment of the agent.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/mavenagi/agents/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an agent

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agents.get(
    organization_reference_id="organizationReferenceId",
    agent_reference_id="agentReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_reference_id:** `str` — The ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**agent_reference_id:** `str` — The ID of the agent.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/mavenagi/agents/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable agent fields 
All fields will overwrite the existing value on the agent only if provided.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agents.patch(
    organization_reference_id="organizationReferenceId",
    agent_reference_id="agentReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_reference_id:** `str` — The ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**agent_reference_id:** `str` — The ID of the agent.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the agent.
    
</dd>
</dl>

<dl>
<dd>

**environment:** `typing.Optional[AgentEnvironment]` — The environment of the agent.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[AgentStatus]` 

Archive the agent with `INACTIVE`, or bring an archived agent back with `ACTIVE`. See `Agent.status`.
While the agent is archived, its scheduled triggers don't run. Unarchiving starts each one again from its next scheduled time; a run missed while archived is skipped.
A patch that unarchives the agent can change other fields too.
    
</dd>
</dl>

<dl>
<dd>

**default_timezone:** `typing.Optional[str]` — The agent's default timezone. This is used when a timezone is not set on a conversation.
    
</dd>
</dl>

<dl>
<dd>

**enabled_pii_categories:** `typing.Optional[typing.Set[PiiCategory]]` 

The PII categories that are enabled for the agent. The set replaces the agent's
current categories: to add one, read the agent and send its current set plus the new one.
    
</dd>
</dl>

<dl>
<dd>

**migrations:** `typing.Optional[AgentMigrationsPatch]` — Changes to where the agent stands in Maven's platform migrations. See `Agent.migrations`.
    
</dd>
</dl>

<dl>
<dd>

**system_fallback_message:** `typing.Optional[str]` 

The system fallback message.

Rejected with reason `VARIANT_REQUIRED` while `SYSTEM_FALLBACK_MESSAGE` is in the agent's `migrations.versionedEntityTypes`; set it in an agent variant through `patchVersionedSettings`.
    
</dd>
</dl>

<dl>
<dd>

**persona:** `typing.Optional[LlmPersona]` — Deprecated. Superseded by charters, which determine agent behavior per round. Has no effect for agents using charters.
    
</dd>
</dl>

<dl>
<dd>

**additional_prompt_text:** `typing.Optional[str]` — Deprecated. Superseded by charters, which determine agent behavior per round. Has no effect for agents using charters.
    
</dd>
</dl>

<dl>
<dd>

**category_generation_prompt_text:** `typing.Optional[str]` 

Deprecated. Use `categoryIntelligentFieldId` instead. Not supported on new agents, and ignored while `categoryIntelligentFieldId` is set.

LLM prompt for category generation.
    
</dd>
</dl>

<dl>
<dd>

**category_intelligent_field_id:** `typing.Optional[EntityIdWithoutAgent]` 

The intelligent field whose value becomes each conversation's category. Send null to clear it.

Must be a `STRING` conversation field on this agent. Giving the field `enumOptions` is highly recommended, so the category comes from a fixed list.

The field must be `ACTIVE` to produce values. While it is inactive, conversations get no category. With agent variants, a conversation gets a category only if the field is active in its variant. Categories are capped at 280 characters.
    
</dd>
</dl>

<dl>
<dd>

**content_safety_violation_response_prompt_text:** `typing.Optional[str]` 

Instructions to an LLM that writes the reply when the user's message is blocked for harmful content (hate, self-harm, sexual or violence). The LLM sees only these instructions and the blocked message, not the agent's charters, knowledge or earlier messages. To send fixed wording, say so in the instructions, for example `Always reply with exactly: "…"`.

A message flagged as a prompt attack always gets the default reply, even when it was also flagged for harmful content. So does every blocked message while this is not set.

Rejected with reason `VARIANT_REQUIRED` while `CONTENT_SAFETY_VIOLATION_RESPONSE_PROMPT_TEXT` is in the agent's `migrations.versionedEntityTypes`; set it in an agent variant through `patchVersionedSettings`.
    
</dd>
</dl>

<dl>
<dd>

**voice:** `typing.Optional[VoiceSettingsPatch]` — Changes to how the agent sounds on voice calls. See `Agent.voice`.
    
</dd>
</dl>

<dl>
<dd>

**reject_questions_without_knowledge:** `typing.Optional[bool]` 

Deprecated. Superseded by charters, which determine agent behavior per round. Has no effect for agents using charters.

Return the system fallback message on all questions that have no relevant knowledge bases or actions.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/mavenagi/agents/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an agent.

<Note>**Required permission:** `delete:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agents.delete(
    organization_reference_id="organizationReferenceId",
    agent_reference_id="agentReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_reference_id:** `str` — The ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**agent_reference_id:** `str` — The ID of the agent.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/mavenagi/agents/client.py">get_versioned_settings</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the agent's system fallback message and content-safety reply instructions.

Maven can turn on versioning for either setting. A versioned setting is listed in the
agent's `migrations.versionedEntityTypes`, and its changes go through agent variants
instead of applying to the agent directly.

- If either setting is versioned, name a variant. Each versioned setting comes back as
  that variant has it: its staged edit if there is one, otherwise what was last
  published; a setting that isn't versioned comes back as the agent has it. Without a
  variant, the request is rejected with reason `VARIANT_REQUIRED`.
- If neither setting is versioned, don't name a variant. Both come back as the agent has
  them. Naming a variant is a 400.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agents.get_versioned_settings(
    organization_reference_id="organizationReferenceId",
    agent_reference_id="agentReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_reference_id:** `str` — The ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**agent_reference_id:** `str` — The ID of the agent.
    
</dd>
</dl>

<dl>
<dd>

**variant_reference_id:** `typing.Optional[str]` — The agent variant to read the settings through, by reference ID.
    
</dd>
</dl>

<dl>
<dd>

**variant_app_id:** `typing.Optional[str]` — The App ID of the agent variant reference. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.agents.<a href="src/mavenagi/agents/client.py">patch_versioned_settings</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the agent's system fallback message and content-safety reply instructions. Only the
fields you send change; send null to clear one.

- A versioned setting (listed in `migrations.versionedEntityTypes`) is staged in the
  variant you name, and goes live when that variant is published.
- A setting that isn't versioned is updated on the agent right away.

Name a variant if any setting you send is versioned (or, when you send none, if either
is versioned), and don't name one otherwise, as for `getVersionedSettings`.

Returns what `getVersionedSettings` returns for the same variant. Without a variant,
versioned settings are left out of the response.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.agents.patch_versioned_settings(
    organization_reference_id="organizationReferenceId",
    agent_reference_id="agentReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_reference_id:** `str` — The ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**agent_reference_id:** `str` — The ID of the agent.
    
</dd>
</dl>

<dl>
<dd>

**variant_id:** `typing.Optional[EntityIdWithoutAgent]` — The agent variant to stage the settings in.
    
</dd>
</dl>

<dl>
<dd>

**system_fallback_message:** `typing.Optional[str]` — Text shown to end users when the system encounters an error while generating a bot response message.
    
</dd>
</dl>

<dl>
<dd>

**content_safety_violation_response_prompt_text:** `typing.Optional[str]` 

Instructions to an LLM that writes the reply when the user's message is blocked for harmful content (hate, self-harm, sexual or violence). The LLM sees only these instructions and the blocked message, not the agent's charters, knowledge or earlier messages. To send fixed wording, say so in the instructions, for example `Always reply with exactly: "…"`.

A message flagged as a prompt attack always gets the default reply, even when it was also flagged for harmful content. So does every blocked message while this is not set.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Analytics
<details><summary><code>client.analytics.<a href="src/mavenagi/analytics/client.py">get_conversation_table</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves structured conversation data formatted as a table, allowing users to group, filter, and define specific metrics to display as columns.

To count conversations, leave `fieldGroupings` empty and add one `count` column. The result
is a single row. Like search, the filter leaves out simulations and conversations that are
not eligible for billing. To count every conversation, set `conversationFilter.simulationFilter`
to `ALL` and list all three `billable` values.

<Note>**Required permission:** `read:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.analytics import (
    ConversationColumnDefinition,
    ConversationGroupBy,
    ConversationMetric_Average,
    ConversationMetric_Count,
    ConversationMetric_Percentile,
)
from mavenagi.conversation import ConversationFilter

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.analytics.get_conversation_table(
    conversation_filter=ConversationFilter(
        languages=["en", "es"],
    ),
    time_grouping="DAY",
    field_groupings=[
        ConversationGroupBy(
            field="Category",
        )
    ],
    column_definitions=[
        ConversationColumnDefinition(
            header="count",
            metric=ConversationMetric_Count(),
        ),
        ConversationColumnDefinition(
            header="avg_first_response_time",
            metric=ConversationMetric_Average(
                target_field="FirstResponseTime",
            ),
        ),
        ConversationColumnDefinition(
            header="percentile_handle_time",
            metric=ConversationMetric_Percentile(
                target_field="HandleTime",
                percentile=25.0,
            ),
        ),
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**field_groupings:** `typing.Sequence[ConversationGroupBy]` 

Specifies the fields by which data should be grouped. Each unique combination forms a row.
At most 3 fields.
If multiple fields are provided, the result is grouped by their unique value combinations.
If empty, all data is aggregated into a single row.
A conversation with no value for a grouped field is left out of every row. The one
exception is `Variant`, which counts conversations without one under `BEFORE_VERSIONING`.
With several groupings, a conversation must have a value for every grouped field to be
counted, so grouping by fields that are often empty, such as `QualityReason`, can return
few or no rows. Group by fewer fields, or filter, to count those conversations.
Note: The field `CreatedAt` should not be used here, all time-based grouping should be done using the `timeGrouping` field.
    
</dd>
</dl>

<dl>
<dd>

**column_definitions:** `typing.Sequence[ConversationColumnDefinition]` — Specifies the metrics to be displayed as columns. Column headers act as keys, with computed metric values as their mapped values. There needs to be at least one column definition in the table request.
    
</dd>
</dl>

<dl>
<dd>

**time_grouping:** `typing.Optional[TimeInterval]` — Defines the time interval for grouping data. If specified, data is grouped accordingly  based on the time they were created. Example: If set to "DAY," data will be aggregated by day.
    
</dd>
</dl>

<dl>
<dd>

**conversation_filter:** `typing.Optional[ConversationFilter]` 

Optional filter applied to refine the conversation data before processing.

The filter's defaults apply even when it is omitted: simulations and conversations that
aren't eligible for billing are left out. To count every conversation, set
`simulationFilter` to `ALL` and list every billing status in `billable`.
    
</dd>
</dl>

<dl>
<dd>

**timezone:** `typing.Optional[str]` 

IANA timezone identifier (e.g., "America/Los_Angeles").
When provided, time-based groupings (e.g., DAY) and date filters are evaluated in this timezone;
otherwise UTC is used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.analytics.<a href="src/mavenagi/analytics/client.py">get_conversation_chart</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches conversation data visualized in a chart format. Supported chart types include pie chart, date histogram, and stacked bar charts.

<Note>**Required permission:** `read:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.analytics import (
    ConversationChartRequest_BarChart,
    ConversationGroupBy,
    ConversationMetric_Count,
)
from mavenagi.conversation import ConversationFilter

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.analytics.get_conversation_chart(
    request=ConversationChartRequest_BarChart(
        conversation_filter=ConversationFilter(
            languages=["en", "es"],
        ),
        bar_definition=ConversationGroupBy(
            field="Category",
        ),
        metric=ConversationMetric_Count(),
        vertical_grouping=ConversationGroupBy(
            field="ResolutionStatus",
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ConversationChartRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.analytics.<a href="src/mavenagi/analytics/client.py">export_conversation_table</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Export the conversation analytics table to a CSV file.

This outputs the current table view defined by the request. For most programmatic use cases, prefer `getConversationTable` and format client-side. The CSV format may change and should not be relied upon by code consumers.

<Note>**Required permission:** `read:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.analytics import (
    ConversationColumnDefinition,
    ConversationGroupBy,
    ConversationMetric_Count,
)

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.analytics.export_conversation_table(
    field_groupings=[
        ConversationGroupBy(
            field="Category",
        ),
        ConversationGroupBy(
            field="Category",
        ),
    ],
    column_definitions=[
        ConversationColumnDefinition(
            metric=ConversationMetric_Count(),
            header="header",
        ),
        ConversationColumnDefinition(
            metric=ConversationMetric_Count(),
            header="header",
        ),
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**field_groupings:** `typing.Sequence[ConversationGroupBy]` 

Specifies the fields by which data should be grouped. Each unique combination forms a row.
At most 3 fields.
If multiple fields are provided, the result is grouped by their unique value combinations.
If empty, all data is aggregated into a single row.
A conversation with no value for a grouped field is left out of every row. The one
exception is `Variant`, which counts conversations without one under `BEFORE_VERSIONING`.
With several groupings, a conversation must have a value for every grouped field to be
counted, so grouping by fields that are often empty, such as `QualityReason`, can return
few or no rows. Group by fewer fields, or filter, to count those conversations.
Note: The field `CreatedAt` should not be used here, all time-based grouping should be done using the `timeGrouping` field.
    
</dd>
</dl>

<dl>
<dd>

**column_definitions:** `typing.Sequence[ConversationColumnDefinition]` — Specifies the metrics to be displayed as columns. Column headers act as keys, with computed metric values as their mapped values. There needs to be at least one column definition in the table request.
    
</dd>
</dl>

<dl>
<dd>

**time_grouping:** `typing.Optional[TimeInterval]` — Defines the time interval for grouping data. If specified, data is grouped accordingly  based on the time they were created. Example: If set to "DAY," data will be aggregated by day.
    
</dd>
</dl>

<dl>
<dd>

**conversation_filter:** `typing.Optional[ConversationFilter]` 

Optional filter applied to refine the conversation data before processing.

The filter's defaults apply even when it is omitted: simulations and conversations that
aren't eligible for billing are left out. To count every conversation, set
`simulationFilter` to `ALL` and list every billing status in `billable`.
    
</dd>
</dl>

<dl>
<dd>

**timezone:** `typing.Optional[str]` 

IANA timezone identifier (e.g., "America/Los_Angeles").
When provided, time-based groupings (e.g., DAY) and date filters are evaluated in this timezone;
otherwise UTC is used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration. You can pass in configuration such as `chunk_size`, and more to customize the request and response.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.analytics.<a href="src/mavenagi/analytics/client.py">get_agent_user_table</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves structured agent user data formatted as a table, allowing users to group, filter,  and define specific metrics to display as columns.
<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.analytics import AgentUserColumnDefinition, AgentUserMetric_Count
from mavenagi.users import AgentUserFilter

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.analytics.get_agent_user_table(
    agent_user_filter=AgentUserFilter(
        search="john",
    ),
    column_definitions=[
        AgentUserColumnDefinition(
            header="user_count",
            metric=AgentUserMetric_Count(),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**column_definitions:** `typing.Sequence[AgentUserColumnDefinition]` 

Specifies the metrics to be displayed as columns.
Only the `count` metric is supported for agent user tables, so each table will have a single column definition using `count`.
    
</dd>
</dl>

<dl>
<dd>

**time_grouping:** `typing.Optional[TimeInterval]` 

Defines the time interval for grouping data. If specified, data is grouped accordingly based on the time they were created.
 Example: If set to "DAY," data will be aggregated by day.
`HOUR` is not supported here, because the agent user filter has no date range.
    
</dd>
</dl>

<dl>
<dd>

**field_groupings:** `typing.Optional[typing.Sequence[AgentUserGroupBy]]` 

Specifies the fields by which data should be grouped. Each unique combination forms a row.
At most 3 fields.
If multiple fields are provided, the result is grouped by their unique value combinations.
If omitted or empty, all data is aggregated into a single row.
`CreatedAt` and `UpdatedAt` are rejected here; group by time with `timeGrouping`.
    
</dd>
</dl>

<dl>
<dd>

**agent_user_filter:** `typing.Optional[AgentUserFilter]` — Optional filter applied to refine the agent user data before processing.
    
</dd>
</dl>

<dl>
<dd>

**timezone:** `typing.Optional[str]` 

IANA timezone identifier (e.g., "America/Los_Angeles").
When provided, time-based groupings (e.g., DAY) and date filters are evaluated in this timezone;
otherwise UTC is used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.analytics.<a href="src/mavenagi/analytics/client.py">get_event_table</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves structured event data formatted as a table, allowing users to group, filter,  and define specific metrics to display as columns.
<Note>**Required permission:** `read:events`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.analytics import (
    EventColumnDefinition,
    EventGroupBy,
    EventMetric_Count,
)
from mavenagi.commons import EventFilter

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.analytics.get_event_table(
    event_filter=EventFilter(
        event_types=["USER"],
    ),
    field_groupings=[
        EventGroupBy(
            field="EVENT_NAME",
        )
    ],
    column_definitions=[
        EventColumnDefinition(
            header="event_count",
            metric=EventMetric_Count(),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**field_groupings:** `typing.Sequence[EventGroupBy]` 

Specifies the fields by which data should be grouped. Each unique combination forms a row.
At most 3 fields.
If multiple fields are provided, the result is grouped by their unique value combinations. 
If empty, all data is aggregated into a single row. 
Note: The field CreatedAt should not be used here, all the time-based grouping should be done using the timeGrouping field.
    
</dd>
</dl>

<dl>
<dd>

**column_definitions:** `typing.Sequence[EventColumnDefinition]` 

Specifies the metrics to be displayed as columns.
Column headers act as keys, with computed metric values as their mapped values.
There needs to be at least one column definition in the table request.
    
</dd>
</dl>

<dl>
<dd>

**time_grouping:** `typing.Optional[TimeInterval]` 

Defines the time interval for grouping data. If specified, data is grouped accordingly based on the time they were created.
 Example: If set to "DAY," data will be aggregated by day.
    
</dd>
</dl>

<dl>
<dd>

**event_filter:** `typing.Optional[EventFilter]` — Optional filter applied to refine the event data before processing.
    
</dd>
</dl>

<dl>
<dd>

**timezone:** `typing.Optional[str]` 

IANA timezone identifier (e.g., "America/Los_Angeles").
When provided, time-based groupings (e.g., DAY) and date filters are evaluated in this timezone;
otherwise UTC is used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.analytics.<a href="src/mavenagi/analytics/client.py">get_event_chart</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches event data visualized in a chart format. Supported chart types include pie chart, date histogram, and stacked bar charts.

<Note>**Required permission:** `read:events`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.analytics import (
    EventChartRequest_BarChart,
    EventGroupBy,
    EventMetric_Count,
)
from mavenagi.commons import EventFilter

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.analytics.get_event_chart(
    request=EventChartRequest_BarChart(
        event_filter=EventFilter(
            event_types=["USER"],
        ),
        bar_definition=EventGroupBy(
            field="EVENT_NAME",
        ),
        metric=EventMetric_Count(),
        vertical_grouping=EventGroupBy(
            field="EVENT_TYPE",
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `EventChartRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AppDirectory
<details><summary><code>client.app_directory.<a href="src/mavenagi/app_directory/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Lists apps available to install on the agent, with filtering and pagination. Each result is a
summary: `get` returns the app's full description, settings schema and instructions.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.app_directory.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[DirectoryAppSortField]` — The field to sort by. Defaults to the app's id.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[AppsFilter]` — Narrows the results. Omit to list everything available to the agent.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.app_directory.<a href="src/mavenagi/app_directory/client.py">search_functions</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Searches the Functions of the apps that `search` shows to the agent. Use it to find a
Function to bind an action to.

Each result is a Function that has a published version, in an ACTIVE state, in an app that
is not archived. Drafts, deleted Functions and INACTIVE Functions are not returned. Results
are newest first by default.

Only a Function whose `functionType` is `ACTION` can run an action. To return only those,
set `filter.functionTypes` to `[ACTION]`.

To bind an action to a result, the Function's app must be installed on the agent. If
`installed` is `NOT_INSTALLED`, install the app with `install` first. Then create an action
with `functionBinding.functionId` set to the result's `functionId` and
`functionBinding.versionId` set to its `publishedVersionId`. The action's parameters must
match the version's: read them, and the code, with `getFunction`.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.app_directory.search_functions()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**filter:** `typing.Optional[DirectoryFunctionsFilter]` — Narrows the results. Omit to search every Function available to the agent.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.app_directory.<a href="src/mavenagi/app_directory/client.py">get_function</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a Function of an app that `search` shows to the agent, with its published version, that
version's parameters and code included. Returns 404 for a Function that `searchFunctions`
does not return. Older versions and drafts are not returned.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.app_directory.get_function(
    app_id="appId",
    function_reference_id="functionReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The app that owns the Function (`functionId.appId`).
    
</dd>
</dl>

<dl>
<dd>

**function_reference_id:** `str` — The Function's reference ID (`functionId.referenceId`).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.app_directory.<a href="src/mavenagi/app_directory/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets an app and its installation status for the agent.

Before installing, read `installationInstructions` for what to gather and set up first, and
`settingsSchema` for the settings `install` takes.

`settings` returns each `HIDDEN` or `PARTIALLY_VISIBLE` entry as a secret reference
(`<kid>:<nonce>:<mac>`), not the secret. The reference is new on every read, so a value that
differs between two reads does not mean that the secret changed or leaked.

Installing is often not the last step. Once the app is installed:

1. Follow `instructions`, the app's post-install steps, filled in for this agent. They can
   name changes to make in the other system, such as a webhook to add.
2. Each `settingsSchema` entry of type `oauth`, including one nested in a `section`, needs a
   person to sign in to the other system, which the API cannot do. Ask someone with access to
   it to open the agent in Agent Designer, go to **Apps**, open this app and click
   **Connect**. Its value sits at the same path in `settings` as the entry in the schema:
   `settings.<key>`, or `settings.<section key>.<key>` inside a section. It is connected once
   that value has an `accessToken` (returned redacted). `status.ok: false` means the
   connection failed and needs **Reconnect**; a missing value means it was never connected.
   Connecting re-runs the app's postInstall hook.
3. An app that imports knowledge creates knowledge bases under its own `appId`, often only
   once its connection works. Find them with `knowledge.searchKnowledgeBases`, request body
   `{"filter": {"appIds": [appId]}}`. Check each import with
   `knowledge.listKnowledgeBaseVersions`: pass the returned `knowledgeBaseId.referenceId` as
   `knowledgeBaseReferenceId` and the same `appId`. `IN_PROGRESS` is still running,
   `SUCCEEDED` is done, `FAILED` needs a look, and `CANCELED` was stopped by a cancel request.
   Both calls need `read:agents`, which a caller holding only app permissions lacks.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.app_directory.get(
    app_id="appId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.app_directory.<a href="src/mavenagi/app_directory/client.py">install</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Installs the app on the agent, or updates settings for an existing installation. Runs the
app's preInstall hook first: the app may store different settings than the ones sent, or
reject them with a 400. When the app names the rejected settings, the 400's `reason` is
`INVALID_SETTINGS` and its `fieldErrors` name each one; otherwise it has no `reason`. If the app returned settings and the stored settings changed while
the hook ran, answers 409; reload them and retry. Re-runs the postInstall lifecycle hook on
each call. Returns the app as `get` does once the install is
done, with its settings and post-install `instructions` filled in for the agent.

The app may not work yet. Finish its setup as `get` describes: follow `instructions`, hand
each `oauth` setting to a person to connect in Agent Designer, and check any knowledge
import.

<Note>**Required permission:** `install:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.app_directory.install(
    app_id="appId",
    settings={"key": "value"},
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**settings:** `typing.Optional[typing.Any]` 

The app's configuration, as an object keyed by setting key.

The keys and accepted values are defined by the app itself: fetch the app with
`get` and read its `settingsSchema`, where every entry carries a `key`, a `type`, and
whether it is `required`. Values are merged into the installation's existing settings:
keys you omit keep their stored value. The server does not currently reject an unknown key.

After the merge, the settings must satisfy the schema, or the request fails with a 400 and
nothing is saved. The error lists every problem as `<path>: <message>` (for example
`Invalid settings: apiKey: required; auth.region: Must be us or eu`), with each entry
named by its path (`apiKey`, `auth.region`, `rules[0].team`), so one corrected request
can fix them all. The checks are:

- Every entry marked `required` has a value. `null`, `""` and `[]` count as missing. An
  entry you leave out that has a `defaultValue` counts as set, but sending it empty does
  not. `oauth` and `image` entries are never required here, because they are set up
  apart from this request.
- Every value matches each of its entry's `validations` patterns. The message is the
  pattern's `errorMessage`. For an `array`, each item is checked. Patterns run with RE2
  syntax, so one that uses a lookaround or a backreference is not checked here.
- A `jsonSchema` entry's value is valid against the entry's `jsonSchema`. A schema that
  uses `pattern` or `patternProperties` anywhere is not checked here.
- A `oneOf` value's `type` names one of the entry's options. The message lists them.

Inside a `oneOf`, only the fields of the option its `type` selects are checked, and inside
a `complexarray` each item's fields are. Sending an empty object installs an app with no
required settings.

`get` returns each secret entry as a secret reference (a new one on every read), not the
secret. Sending a reference back unchanged here keeps the stored secret, so a settings
object can be read, edited and written back whole. See `MarketplaceAppDetail.settings` for
what each entry returns.

The value's JSON type follows the entry's `type`:

| Entry type | Value |
| --- | --- |
| `text`, `multiline`, `color`, `dropdown` | string |
| `number` | number |
| `checkbox`, `switch` | boolean |
| `array` | list of strings |
| `complexarray` | list of objects |
| `oneOf`, `jsonSchema` | object matching the entry's schema |
| `section` | object keyed by the section's field keys |
| `oauth`, `image` | omitted (see below) |

`image` entries are file settings. Do not send their bytes here: upload them first with
`getSettingUploadUrl` using the same setting key, and the stored file is picked up
automatically. To remove an image, send an empty string for its key. A URL string sent for
an `image` key is stored, but the next read replaces it with a link to a file that was never
uploaded, so the image appears broken. A person connects `oauth` entries after install.

```json
{
  "settings": {
    "acme.api.key": "sk-live-...",
    "acme.region": "us-east-1",
    "acme.sync.enabled": true,
    "acme.retry.count": 3
  }
}
```
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.app_directory.<a href="src/mavenagi/app_directory/client.py">uninstall</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Uninstalls the app from the agent, and deletes the actions and triggers it created.

<Note>**Required permission:** `install:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.app_directory.uninstall(
    app_id="appId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.app_directory.<a href="src/mavenagi/app_directory/client.py">get_setting_download_url</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a url for downloading a file app setting.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.app_directory.get_setting_download_url(
    app_id="appId",
    settings_key="settingsKey",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**settings_key:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.app_directory.<a href="src/mavenagi/app_directory/client.py">get_setting_upload_url</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Gets a presigned url for uploading a file app setting before installation.
Upload the file by sending its bytes in an HTTP PUT to the returned url.
The file must be a PNG, JPEG, SVG or web font of at most 2 MB. Once uploaded, it is read back
as the key's value, including for a key that was cleared. That value, like the returned
download URL, serves the file as a download. An `<img>` element or a CSS `@font-face` rule
shows it, but a browser that opens the URL directly downloads the file and does not show it.

`settingsKey` is the setting's full path in the app's settings schema. For an image inside a
`section`, join the section's key and the image's key with a dot, such as `branding.logo`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.app_directory.get_setting_upload_url(
    app_id="appId",
    settings_key="settingsKey",
    content_length=1,
    content_type="contentType",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**settings_key:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**content_length:** `int` 
    
</dd>
</dl>

<dl>
<dd>

**content_type:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## AppSettings
<details><summary><code>client.app_settings.<a href="src/mavenagi/app_settings/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for app settings which have the `$index` key set to the provided value.

Searches only the installations of the calling app, the app whose credentials make the request.

You can set the `$index` key using the Update app settings API.

<Warning>This API currently requires an organization ID and agent ID for any agent which is installed on the app. This requirement will be removed in a future update.</Warning>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.app_settings.search(
    index="index",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**index:** `str` — Will return all settings which have the `$index` key set to the provided value.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.app_settings.<a href="src/mavenagi/app_settings/client.py">get</a>()</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the settings of the calling app's installation on the agent. The calling app is the app
whose credentials make the request, so this cannot read another app's settings. Returns 404
when the calling app is not installed on the agent. To read another app's settings, use the
app directory `get` endpoint with that app's ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.app_settings.get()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.app_settings.<a href="src/mavenagi/app_settings/client.py">update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the settings of the calling app's installation on the agent. The calling app is the
app whose credentials make the request, so this cannot change another app's settings. To
change another app's settings, use the app directory `install` endpoint with that app's ID.

Performs a merge of the provided settings with the existing app settings.

- If a new key is provided, it will be added to the app settings.
- If an existing key is provided, it will be updated.
- No keys will be removed.

Note that if an array value is provided it will fully replace an existing value as arrays cannot be merged.

Returns the full app settings after the merge, including keys that were not in the request. This is the same object that Get app settings returns.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.app_settings.update(
    request={"string": {"key": "value"}},
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `typing.Dict[str, typing.Optional[typing.Any]]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Apps
<details><summary><code>client.apps.<a href="src/mavenagi/apps/client.py">create_or_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create an app your organization owns, or replace one it already owns: every field the request
leaves out is cleared. To change only some fields, use `patch`. Send `categories`,
`capabilities`, `links` and `settingsSchema` every time, as `[]` when the app has none.

In `settingsSchema`, give each value its own typed entry, and use a `complexarray` for a list of
items. Do not make a person paste JSON into a `text` or `multiline` entry, and do not use the
deprecated `jsonSchema` type. See
[Choose a field type](https://developers.mavenagi.com/docs/documentation/configuration-and-integration/installation-settings#choose-a-field-type).

App IDs are unique across Maven, so an ID another organization uses, or a deleted app used, is a
409. Requesting a permission you don't hold is a 403.

A new app is in development: only your organization can see it in the app directory, and install
it on its agents with the app directory's install (`POST /v1/directory/{appId}/install`). Its code
runs as Functions, which you add with the Functions API. This API can't make the app public or
share it with other organizations. To set the app's logo, use `getLogoUploadUrl`.

It can also replace an app with a hosted deployment, made in App Studio. The app keeps its
deployment. It can't change the permissions of an app other organizations can install, because
the change would reach them with no consent (409).

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import SettingsSchemaEntry_Text

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.apps.create_or_update(
    id="order-lookup",
    name="Order lookup",
    short_description="Looks up an order's status.",
    categories=["CUSTOMER_SUPPORT"],
    capabilities=["ACTIONS"],
    links=[],
    settings_schema=[
        SettingsSchemaEntry_Text(
            key="apiKey",
            display_name="API key",
        )
    ],
    requested_permissions=["read:conversations"],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**id:** `str` 

The app's ID, unique across Maven: 3 to 24 lowercase letters, numbers or hyphens, with no two
hyphens in a row. It can't begin with `integration`, `sandbox`, `production` or `development`,
and can't be a reserved word such as `api`, `app`, `mcp` or `test`.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — Display name shown in the app directory. At most 191 characters.
    
</dd>
</dl>

<dl>
<dd>

**categories:** `typing.Sequence[AppCategory]` — Categories the app is filed under in the directory.
    
</dd>
</dl>

<dl>
<dd>

**capabilities:** `typing.Sequence[AppCapability]` — The kinds of functionality the app provides, such as actions, triggers, or knowledge bases.
    
</dd>
</dl>

<dl>
<dd>

**links:** `typing.Sequence[Link]` 

Supporting links published by the author, such as documentation or a privacy policy. Their URLs
may use [placeholders](https://developers.mavenagi.com/docs/documentation/configuration-and-integration/placeholders) such as `${appHost}`, but never settings: links are public.
    
</dd>
</dl>

<dl>
<dd>

**settings_schema:** `SettingsSchema` 

The settings the app accepts. Drives the install form, and describes which values are files
rather than plain values.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Full description shown on the app's detail page.
    
</dd>
</dl>

<dl>
<dd>

**requested_permissions:** `typing.Optional[typing.Sequence[str]]` 

The Maven API permissions the app's Functions get when they run, such as `read:conversations`.
Defaults to none. You can request only permissions you hold yourself. A Function's token
carries only the ones that act on one agent: `ask:agent`, `create:simulations`, `read:agents`,
`edit:agents`, `read:organization`, and reading, editing and deleting conversations and
documents. The list is stored with each permission once, and a list too long for the app's
token is refused with a 400.
    
</dd>
</dl>

<dl>
<dd>

**short_description:** `typing.Optional[str]` — One-line summary shown on the app's card in the directory listing.
    
</dd>
</dl>

<dl>
<dd>

**installation_instructions:** `typing.Optional[str]` 

Guidance shown while installing the app, for example how to obtain the credentials it asks for.
May use [placeholders](https://developers.mavenagi.com/docs/documentation/configuration-and-integration/placeholders) such as `${agentId}`.
    
</dd>
</dl>

<dl>
<dd>

**instructions:** `typing.Optional[str]` — Guidance shown once the app is installed. May use [placeholders](https://developers.mavenagi.com/docs/documentation/configuration-and-integration/placeholders), settings included.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/mavenagi/apps/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an app your organization owns, as `createOrUpdate` and `patch` return it. An app your
organization doesn't own, or that doesn't exist, is a 403. A deleted app is a 403 too, so to
confirm a delete, check that `search` no longer lists the app.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.apps.get(
    app_id="appId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The ID of the app.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/mavenagi/apps/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Change some fields of an app your organization owns. Fields the request leaves out keep their
values. Set a text field to null to clear it; send `[]` to empty a list.

An app your organization doesn't own, or that doesn't exist, is a 403. Requesting a permission
you don't hold is a 403. It can also change an app with a hosted deployment, made in App Studio.
The app keeps its deployment. It can't change the permissions of an app other organizations can
install, because the change would reach them with no consent (409).

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.apps.patch(
    app_id="appId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The ID of the app to change.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Display name shown in the app directory. At most 191 characters.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Full description shown on the app's detail page.
    
</dd>
</dl>

<dl>
<dd>

**short_description:** `typing.Optional[str]` — One-line summary shown on the app's card in the directory listing. At most 191 characters.
    
</dd>
</dl>

<dl>
<dd>

**categories:** `typing.Optional[typing.Sequence[AppCategory]]` — Categories the app is filed under in the directory.
    
</dd>
</dl>

<dl>
<dd>

**capabilities:** `typing.Optional[typing.Sequence[AppCapability]]` — The kinds of functionality the app provides, such as actions, triggers, or knowledge bases.
    
</dd>
</dl>

<dl>
<dd>

**installation_instructions:** `typing.Optional[str]` — Guidance shown while installing the app, for example how to obtain the credentials it asks for.
    
</dd>
</dl>

<dl>
<dd>

**instructions:** `typing.Optional[str]` — Guidance shown once the app is installed.
    
</dd>
</dl>

<dl>
<dd>

**links:** `typing.Optional[typing.Sequence[Link]]` — Supporting links, such as documentation or a privacy policy.
    
</dd>
</dl>

<dl>
<dd>

**settings_schema:** `typing.Optional[SettingsSchema]` 

The settings the app accepts, which the person installing it fills in. Give each value its own
typed entry, and use a `complexarray` for a list of items. Do not make a person paste JSON into
a `text` or `multiline` entry, and do not use the deprecated `jsonSchema` type. See
[Choose a field type](https://developers.mavenagi.com/docs/documentation/configuration-and-integration/installation-settings#choose-a-field-type).
    
</dd>
</dl>

<dl>
<dd>

**requested_permissions:** `typing.Optional[typing.Sequence[str]]` — The Maven API permissions the app's Functions get when they run. You can request only permissions you hold yourself. The list is stored with each permission once, and a list too long for the app's token is refused with a 400.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/mavenagi/apps/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the apps your organization owns, newest first unless `sortDesc` is false, with how many
agents each is installed on. Includes each agent's own app, which holds that agent's Functions.
Each result is a summary: `get` returns the app's full description, settings schema and
instructions.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.apps.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/mavenagi/apps/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an app your organization owns. An app your organization doesn't own, or that doesn't exist,
is a 403.

An app that is still installed on any agent can't be deleted: uninstall it everywhere first, or
the request fails with a 409. Its `installCount` says how many agents have it, and the app
directory shows whether a given agent does; uninstall it from each with the app directory's
uninstall (`DELETE /v1/directory/{appId}/install`). That includes agents in other organizations
an app is public or shared with, which only those organizations can uninstall.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.apps.delete(
    app_id="appId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The ID of the app to delete.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/mavenagi/apps/client.py">get_logo_upload_url</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a URL to upload the logo of an app your organization owns. Upload the file with an HTTP PUT
of its bytes to `uploadUrl`, with the `Content-Type` and `Content-Length` of this request and
the header `x-ms-blob-type: BlockBlob`. Some storage needs that header, and all storage accepts
it. The file must be a PNG, JPEG or SVG of at most 2 MB. The upload replaces the app's logo
immediately: no other call is necessary. The upload URL is valid for a short time only.

`logoUrl` returns only a PNG, JPEG or SVG of at most 2 MB. If you upload a different file, the
app has no logo. `logoUrl` serves the file as a download. An `<img>` element shows it, but a
browser that opens the URL directly downloads the file and does not show it.

`get`, `createOrUpdate` and `patch` return the logo as `logoUrl`. When the app has no logo,
`logoUrl` is not set. To remove the logo, use `deleteLogo`. This endpoint and `deleteLogo` also
work on an app with a hosted deployment, made in App Studio.

An app your organization doesn't own, or that doesn't exist, is a 403. A different file type, or
a file larger than 2 MB, is a 400.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.apps.get_logo_upload_url(
    app_id="order-lookup",
    content_type="image/png",
    content_length=20480,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The ID of the app.
    
</dd>
</dl>

<dl>
<dd>

**content_type:** `str` — The file's media type, `image/png`, `image/jpeg` or `image/svg+xml`.
    
</dd>
</dl>

<dl>
<dd>

**content_length:** `int` — The file's size in bytes, at most 2097152 (2 MB).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.apps.<a href="src/mavenagi/apps/client.py">delete_logo</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Remove the logo of an app your organization owns. After this, `get` returns no `logoUrl`. An app
with no logo is not an error. An app your organization doesn't own, or that doesn't exist, is a
403.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.apps.delete_logo(
    app_id="appId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `str` — The ID of the app.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Assets
<details><summary><code>client.assets.<a href="src/mavenagi/assets/client.py">initiate_upload</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Initiate an upload. 
Returns a pre-signed URL for direct file upload and an asset ID for subsequent operations.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.assets.initiate_upload(
    type="type",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**type:** `str` 

The mime-type of the attachment. Supported types are:
- image/jpeg
- image/jpg
- image/png
- image/gif
- image/webp
- application/pdf
- text/plain
- text/markdown
- text/x-markdown
- text/csv
- application/vnd.openxmlformats-officedocument.wordprocessingml.document
- application/vnd.openxmlformats-officedocument.spreadsheetml.sheet
- application/vnd.openxmlformats-officedocument.presentationml.presentation
- application/msword
- application/vnd.ms-excel
- application/vnd.ms-powerpoint
- application/x-subrip
- audio/aac
- audio/mpeg
- audio/mp4
- audio/wav
- audio/ogg
- video/mp4
- video/webm
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — An optional name for the attachment.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.assets.<a href="src/mavenagi/assets/client.py">commit_upload</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Commit an upload after successful file transfer.
Updates the asset status and makes it available for use.

An asset is committed once. Committing it again with the same checksum is safe while its file
is unchanged, so a client can retry a commit; a different checksum returns a 409. Once
committed, don't write to the upload URL again, even with the same bytes: committing after
that may return a 409, and the file then has to be uploaded as a new asset.

Commit within 30 minutes after the upload URL expires. A first commit after that returns a
409, and the file has to be uploaded as a new asset.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.assets.commit_upload(
    asset_reference_id="assetReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**asset_reference_id:** `str` — The reference ID of the asset to commit (provided by the initiate call). All other entity ID fields are inferred from the API request.
    
</dd>
</dl>

<dl>
<dd>

**checksum:** `typing.Optional[str]` — MD5 hex digest of the uploaded file. When provided, used to verify blob integrity.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Capabilities
<details><summary><code>client.capabilities.<a href="src/mavenagi/capabilities/client.py">get_capability</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetch one of an agent's capabilities by its type and reference ID.

The response carries the same fields the capability's own API returns, so an Action read
here and an Action read from the Actions API are the same object. Intelligent Fields are the
one exception: their own API also returns the charters referencing the field, which this
endpoint leaves out.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.capabilities.get_capability(
    capability_type="ACTION",
    reference_id="referenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**capability_type:** `CapabilityType` — Which kind of capability to fetch.
    
</dd>
</dl>

<dl>
<dd>

**reference_id:** `str` — The capability's reference ID, unique within its type and app.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` 

The app that owns the capability. Defaults to the calling app, which is what an app
managing its own capabilities wants.
    
</dd>
</dl>

<dl>
<dd>

**variant_reference_id:** `typing.Optional[str]` 

The agent variant to read an intelligent field through, by reference ID.
Required for an intelligent field on an agent with versioned intelligent fields; a
request that omits it there is rejected with reason `VARIANT_REQUIRED`. Otherwise,
if omitted, the agent's only variant is used, as its snapshot has it. When a variant
is named, its staged edits are included: a field with a staged edit is returned at
that edit, a field created in the variant is returned, and a field deleted in the
variant, whether the delete is staged or already in its snapshot, returns 404.
The other capability types aren't versioned and are the same in every variant,
though a named variant must still exist.
    
</dd>
</dl>

<dl>
<dd>

**variant_app_id:** `typing.Optional[str]` — The app that owns the agent variant. Defaults to the calling app.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.capabilities.<a href="src/mavenagi/capabilities/client.py">patch_capability</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Change the fields every capability has, whatever kind it is: whether the agent uses it,
its name and its description. Setting `status` is the publish and unpublish operation.
Only the fields present in the request body are changed.

An intelligent field's name cannot be changed after creation, so `name` is rejected for
one. An action, trigger or conversation kickoff takes a `name` or `description` only when
it has a `functionBinding`; for one without, the request fails with a 400. The app that
registered such a capability sets its name and description, and registers them again
when it is installed or updated. Settings particular to a kind are changed through that
capability's own API.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.capabilities.patch_capability(
    capability_type="ACTION",
    reference_id="referenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**capability_type:** `CapabilityType` — Which kind of capability to update.
    
</dd>
</dl>

<dl>
<dd>

**reference_id:** `str` — The capability's reference ID, unique within its type and app.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The app that owns the capability. Defaults to the calling app.
    
</dd>
</dl>

<dl>
<dd>

**variant_reference_id:** `typing.Optional[str]` 

The agent variant to stage an intelligent field's status change in, by reference ID.
Required for an intelligent field on an agent with versioned intelligent fields; a
request that omits it there is rejected with reason `VARIANT_REQUIRED`.
The other capability types aren't versioned and are the same in every variant,
though a named variant must still exist.
    
</dd>
</dl>

<dl>
<dd>

**variant_app_id:** `typing.Optional[str]` — The app that owns the agent variant. Defaults to the calling app.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[CapabilityStatus]` 

Whether the agent uses this capability. Use ACTIVE to start and INACTIVE to stop;
deleting is done through the delete endpoint, so DELETED is rejected here.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The capability's display name. Must not be blank.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` 

What the capability does. Must not be blank. An intelligent field's description
is at most 1024 characters.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.capabilities.<a href="src/mavenagi/capabilities/client.py">delete_capability</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete one of an agent's capabilities. The agent stops using it, and it stops being
addressable: a later get, patch or delete of the same capability is a 404, and it no longer
appears in search.

With `variantReferenceId`, an intelligent field's delete is staged in that variant instead,
and takes effect when the variant is committed. Until then the agent keeps using the field,
and only a later patch or delete through the same variant is a 404.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.capabilities.delete_capability(
    capability_type="ACTION",
    reference_id="referenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**capability_type:** `CapabilityType` — Which kind of capability to delete.
    
</dd>
</dl>

<dl>
<dd>

**reference_id:** `str` — The capability's reference ID, unique within its type and app.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The app that owns the capability. Defaults to the calling app.
    
</dd>
</dl>

<dl>
<dd>

**variant_reference_id:** `typing.Optional[str]` 

The agent variant to stage an intelligent field's delete in, by reference ID.
Required for an intelligent field on an agent with versioned intelligent fields; a
request that omits it there is rejected with reason `VARIANT_REQUIRED`.
The other capability types aren't versioned and are the same in every variant,
though a named variant must still exist.
    
</dd>
</dl>

<dl>
<dd>

**variant_app_id:** `typing.Optional[str]` — The app that owns the agent variant. Defaults to the calling app.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.capabilities.<a href="src/mavenagi/capabilities/client.py">simulate_capability</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Run one of an agent's capabilities once, as a simulation, and return what it produced.

The caller supplies everything the capability reads, so it runs in isolation: no
conversation or agent user has to exist first. The capability's app is called with mode
`SIMULATION`. What the app does in that mode is up to the app, and the platform does not
stop it from acting on real systems.

A simulated run is not recorded. It returns its result here and never appears in
capability execution search.

Actions, conversation kickoffs and event triggers can be simulated today. An event trigger
is given one event the caller describes in full; the event is never stored, and its user
does not have to exist. Intelligent fields cannot be simulated.

<Note>**Required permission:** `create:simulations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.capabilities import CapabilitySimulationInput_Action

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.capabilities.simulate_capability(
    capability_type="ACTION",
    reference_id="referenceId",
    request=CapabilitySimulationInput_Action(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**capability_type:** `CapabilityType` — Which kind of capability to simulate. Must match the body's `capabilityType`.
    
</dd>
</dl>

<dl>
<dd>

**reference_id:** `str` — The capability's reference ID, unique within its type and app.
    
</dd>
</dl>

<dl>
<dd>

**request:** `CapabilitySimulationInput` 
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The app that owns the capability. Defaults to the calling app.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.capabilities.<a href="src/mavenagi/capabilities/client.py">check_for_upgrade</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Compare the Function version a capability is bound to with its Function's published
version, and list how the published version's parameters differ from the bound one's.

An upgrade is available when the capability is bound, its Function has not been deleted,
and the Function's published version was created after the bound one. Adopt it by patching
the capability's `functionBinding` through its own API, with an Action's
`userFormParameters` in the same request when the parameters change.

Only Actions, Triggers and Conversation Kickoffs can be bound to a Function, so any other
type is rejected with a 400.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.capabilities.check_for_upgrade(
    capability_type="ACTION",
    reference_id="referenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**capability_type:** `CapabilityType` — Which kind of capability to check.
    
</dd>
</dl>

<dl>
<dd>

**reference_id:** `str` — The capability's reference ID, unique within its type and app.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The app that owns the capability. Defaults to the calling app.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.capabilities.<a href="src/mavenagi/capabilities/client.py">search_capabilities</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search an agent's capabilities of every kind at once, newest first by default.

Returns the fields every capability shares. Fetch one by its type and reference ID for the
settings particular to its kind.

Sorting by `NAME` or `TYPE` instead orders ascending unless `sortDesc` says otherwise;
`sortDesc` overrides the default either way.

Deleted capabilities are never returned.

Pagination is limited to the first 10,000 matching capabilities: `(page + 1) * size` must
not exceed 10,000, and a request beyond that is rejected with a 400. Add filters to reach
later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.capabilities.search_capabilities()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**capability_types:** `typing.Optional[typing.Sequence[CapabilityType]]` — Only return capabilities of these kinds. Omit for every kind.
    
</dd>
</dl>

<dl>
<dd>

**statuses:** `typing.Optional[typing.Sequence[CapabilityStatus]]` 

Only return capabilities the agent does or does not use. Deleted capabilities are
never searchable, so `DELETED` is rejected here rather than matching nothing.
    
</dd>
</dl>

<dl>
<dd>

**app_ids:** `typing.Optional[typing.Sequence[str]]` — Only return capabilities owned by these apps.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — Only return capabilities whose name matches this text.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Only return capabilities whose description matches this text.
    
</dd>
</dl>

<dl>
<dd>

**user_interaction_required:** `typing.Optional[bool]` 

Only return capabilities that do or do not require user interaction. Only Actions
can require it, so filtering on true returns Actions alone.
    
</dd>
</dl>

<dl>
<dd>

**function_ids:** `typing.Optional[typing.Sequence[EntityIdWithoutAgent]]` 

Only return capabilities bound to one of these Functions, at any version. Each ID
has `type` `FUNCTION` and names the Function by its `appId` and `referenceId`, as
a capability's `functionBinding.functionId` does. Only Actions, Triggers and
Conversation Kickoffs can be bound to a Function. At most 50.
    
</dd>
</dl>

<dl>
<dd>

**sort_id:** `typing.Optional[CapabilitySortField]` — The field to sort by. Defaults to when the capability was created.
    
</dd>
</dl>

<dl>
<dd>

**variant_id:** `typing.Optional[EntityIdWithoutAgent]` 

The agent variant to read intelligent field versions through. Required on an agent
with versioned intelligent fields unless `capabilityTypes` excludes them; a
request that omits it there is rejected with reason `VARIANT_REQUIRED`. Otherwise,
if omitted, the agent's only variant is used, as its snapshot has it. When a
variant is named, its staged edits are included: each field is listed once, at its
staged edit if it has one, and a field deleted in the variant, whether the delete is
staged or already in its snapshot, is left out.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.capabilities.<a href="src/mavenagi/capabilities/client.py">search_capability_executions</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the recorded runs of an agent's capabilities, newest first by default. An execution
is one run of one capability for one subject, with its outcome and timing: an Event
Trigger notifying its app, or a Conversation Kickoff running when a conversation started.

Pass a conversation in `subjectIds` to get the executions recorded against it. An
`EVENT_CREATED` trigger records the event as its subject, so pass the event's ID to find
those.

Results can trail a run by a few seconds. Executions are searchable for 90 days.

Pagination is limited to the first 10,000 matching executions: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow `createdAfter` and
`createdBefore` to reach later results.

Each execution includes `message` only when the caller also has `read:conversations`.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityId

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.capabilities.search_capability_executions(
    subject_ids=[
        EntityId(
            reference_id="conversation-123",
            app_id="zendesk",
            organization_id="acme",
            agent_id="support",
            type="CONVERSATION",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subject_ids:** `typing.Optional[typing.Sequence[EntityId]]` 

Only return executions for these subjects: conversations, inbox items or events.
Same shape as the `subjectId` on a returned execution. At most 100 ids.

Filtering by feedback is not supported and is rejected with a 400. Feedback
subjects come only from deprecated `FEEDBACK_CREATED` triggers; switch those to
`EVENT_CREATED` triggers, whose event subjects can be filtered on.
    
</dd>
</dl>

<dl>
<dd>

**capability_types:** `typing.Optional[typing.Sequence[CapabilityType]]` 

Only return executions of these kinds of capability. Event Triggers and
Conversation Kickoffs record executions today.
    
</dd>
</dl>

<dl>
<dd>

**capability_ids:** `typing.Optional[typing.Sequence[EntityId]]` 

Only return executions of these capabilities. Same shape as the `capabilityId` on
a returned execution. At most 100 ids.
    
</dd>
</dl>

<dl>
<dd>

**statuses:** `typing.Optional[typing.Sequence[CapabilityExecutionStatus]]` — Only return executions in these states.
    
</dd>
</dl>

<dl>
<dd>

**simulation_filter:** `typing.Optional[SimulationFilter]` 

Whether to include executions from simulations. Defaults to `ALL`, so a
simulation conversation's executions are found by its ID like any other.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[dt.datetime]` — Only return executions whose `createdAt` is on or after this timestamp.
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[dt.datetime]` — Only return executions whose `createdAt` is on or before this timestamp.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Charters
<details><summary><code>client.charters.<a href="src/mavenagi/charters/client.py">create_or_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new charter or update an existing one. Charters are governing
documents that combine a precondition (when the charter applies), a manual
(what the LLM should do), and the knowledge bases and actions the charter
makes available.

The response is the saved charter. Report its ID and `status` to whoever asked for the
change: the ID names the charter in later calls, and only an active charter applies.

All charters in an agent form a tree (forest / multi-roots). When a
charter is matched on a round, all its ancestor charters will be
incorporated. Non-leaf charters are referred to as a charter group.

Charters may specify a 0-indexed custom `userRank` that indicates
preferences among its siblings. The rank is currently only meaningful
for leaf charters as we enforce mutual exclusion among the leafs and
pick only the highest ranked (lowest numerical value) leaf to include in
the round. userRank may have gaps.

A charter saved as `ACTIVE` applies to the agent's conversations from its next reply. Create a new
charter `INACTIVE` and activate it with `patch` once its manual, precondition and references are
complete. An agent has a limit on how many charters can be `ACTIVE` at once. A change into `ACTIVE`
past that limit is rejected with a 400 whose message gives the limit; charters that are already
`ACTIVE` stay editable. `childrenExclusionPolicy` is not part of this request; set it with `patch`.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.charters import CharterReferences
from mavenagi.commons import (
    ConversationPrecondition_Tags,
    EntityIdBase,
    Precondition_Conversation,
)

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.charters.create_or_update(
    charter_id=EntityIdBase(
        reference_id="cancellation-flow",
    ),
    name="Cancellation Flow",
    manual="Guide the user through the cancellation process with empathy. Always confirm their intent before proceeding.",
    precondition=Precondition_Conversation(
        value=ConversationPrecondition_Tags(
            tags={"cancellation"},
        )
    ),
    status="ACTIVE",
    type="STANDARD",
    references=CharterReferences(
        knowledge_bases=[],
        action_ids=[],
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**charter_id:** `EntityIdBase` — ID that uniquely identifies this charter.
    
</dd>
</dl>

<dl>
<dd>

**status:** `CharterStatus` — Desired lifecycle status.
    
</dd>
</dl>

<dl>
<dd>

**references:** `CharterReferences` 

Context items (knowledge bases and actions) this charter makes available.
Maximum 50 knowledge bases and 50 actions per charter.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — Display name for this charter or group. At most 64 characters; a longer name is rejected with a 400.
    
</dd>
</dl>

<dl>
<dd>

**parent_charter_id:** `typing.Optional[EntityId]` 

The fully-qualified ID of the parent charter. Send null to place this charter at the
root level -- the field is nullable rather than optional, so null is meaningful and
distinct from absent.

The resulting tree must remain acyclic. A write that would make this charter its own
ancestor is rejected with a 400 and leaves the tree unchanged.
    
</dd>
</dl>

<dl>
<dd>

**precondition:** `typing.Optional[Precondition]` 

The rule controlling when this charter applies. Preconditions on
ancestor charters are AND'd together with this charter's own
precondition to determine whether there is a match. When null, the
charter is a wildcard and always matches (subject to ancestor
preconditions still combining with AND logic).

Shown in Agent Designer as the charter's "Segment". A null precondition shows as "All conversations".
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[CharterType]` 

The behavioral mode for this charter. Defaults to STANDARD when omitted.

Set at creation and immutable afterward. When updating an existing charter (via
createOrUpdate), this field must either be omitted or repeat the charter's current
type — a differing value is rejected. There is no way to change a charter's type once
created. (Recreating a deleted charter is a create, so it may pick any type.)

STRICT_RETURN charters cannot have children, and reference neither knowledge bases nor
actions: no charter may name a STRICT_RETURN charter as its parent.
    
</dd>
</dl>

<dl>
<dd>

**user_rank:** `typing.Optional[int]` 

User-defined 0-indexed rank among siblings.

The rank is currently only meaningful for leaf charters as we enforce
mutual exclusion among the leafs and pick only the highest ranked
(lowest numerical value) leaf to include in the round. userRank may have
gaps.

Lower rank = higher priority. When provided and conflicts with an
existing sibling, siblings at that rank and above are shifted up by 1
(like linked list semantics). When omitted on create, auto-assigned as
`max(siblings.userRank) + 1` (0 if no siblings).
    
</dd>
</dl>

<dl>
<dd>

**variant_id:** `typing.Optional[EntityIdWithoutAgent]` 

On a write request, the agent variant to stage the write in. On a response, it is set
only on each side of a working-set diff, naming the variant that side comes from; every
other charter response, and every staged-edit payload, leaves it unset.

While charters are versioned for the agent, a write is staged in this variant's
working set rather than applied to the agent's live configuration, and a write that
names no variant is rejected with `VARIANT_REQUIRED`. While they aren't, a write that
names a variant is rejected. An unknown variant is a 404.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — A plain text description of this charter, at most 1,024 characters. If not set, existing description is preserved if present.
    
</dd>
</dl>

<dl>
<dd>

**manual:** `typing.Optional[str]` 

Optional additional natural language instruction text when this
charter matches. Manuals concatenate with ancestor charter manuals
before delivery. Its length is limited, and a longer manual is
rejected with a 400 whose message gives the limit; split longer
instructions across charters.

If not set, existing manual is preserved if present.

Shown in Agent Designer as "Manual", or "Return text" when `type` is `STRICT_RETURN`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.charters.<a href="src/mavenagi/charters/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a charter by its reference ID.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.charters.get(
    charter_reference_id="cancellation-flow",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**charter_reference_id:** `str` — The reference ID of the charter to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the charter to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**variant_reference_id:** `typing.Optional[str]` 

The agent variant reference ID to read the charter through. Its staged edits are
included: a charter with a staged edit is read at that edit, a charter created in the
variant is included, and a charter deleted in the variant, whether the delete is
staged or already in its snapshot, is a 404, as is one the variant doesn't carry. If
not provided, the request is rejected with `VARIANT_REQUIRED` while charters are
versioned for the agent, and otherwise reads through the agent's single variant, as
its snapshot has it, or the published charters while variant reads are off.
    
</dd>
</dl>

<dl>
<dd>

**variant_app_id:** `typing.Optional[str]` — The App ID of the agent variant reference. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.charters.<a href="src/mavenagi/charters/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable fields on a charter. Only provided fields are modified.

To move a charter within the tree, set `parentCharterId`.
To promote to root level, set `parentCharterId` explicitly to null.

**Status behavior**:
  - Setting `status` to `INACTIVE` applies only to the targeted charter;
    it does not cascade to descendants. However, its descendants will no
    longer be incorporated at runtime.
  - Setting `status` to `ACTIVE` applies only to the targeted charter.
    The caller is responsible for ensuring ancestor charters are also `ACTIVE`
    if the full subtree should be reachable at runtime.

**userRank conflict resolution**: When `userRank` is set to a value already held by a
sibling, siblings at that rank and above are shifted up by 1 (like linked list semantics).
The caller does not need to manage uniqueness explicitly.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import (
    ConversationPrecondition_Tags,
    Precondition_Conversation,
)

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.charters.patch(
    charter_reference_id="cancellation-flow",
    precondition=Precondition_Conversation(
        value=ConversationPrecondition_Tags(
            tags={"cancellation"},
        )
    ),
    status="ACTIVE",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**charter_reference_id:** `str` — The reference ID of the charter to patch.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the charter to update. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The display name of the charter. At most 64 characters.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — A plain text description, at most 1,024 characters. Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**manual:** `typing.Optional[str]` — The instruction text. Its length is limited; a longer manual is rejected with a 400 whose message gives the limit. Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**parent_charter_id:** `typing.Optional[EntityId]` 

Move this charter to a new parent. Omit to leave the current parent unchanged.
To promote this charter to root level instead, set the field explicitly to null.

The resulting tree must remain acyclic. A move that would make this charter its own
ancestor is rejected with a 400 and leaves the tree unchanged.
    
</dd>
</dl>

<dl>
<dd>

**precondition:** `typing.Optional[Precondition]` 

The rule controlling when this charter applies. Replaces the charter's existing
rule outright -- this is not a merge. Set to null to make this charter a
wildcard, removing the rule. Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[CharterStatus]` 

The lifecycle status of this charter. A change to `ACTIVE` is rejected with a 400 once the
agent has reached its limit of `ACTIVE` charters.
    
</dd>
</dl>

<dl>
<dd>

**children_exclusion_policy:** `typing.Optional[CharterChildrenExclusionPolicy]` 

Whether this charter's children mutually exclude each other.
Omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**user_rank:** `typing.Optional[int]` 

User-defined rank among siblings. When combined with `parentCharterId`,
the rank is interpreted relative to the **new** sibling group, not the
current one. Siblings in the destination at or above the target rank are
shifted up by 1. Omit to keep the current rank value (which will still
be applied to the new sibling group if `parentCharterId` is also changing).
    
</dd>
</dl>

<dl>
<dd>

**references:** `typing.Optional[CharterPatchReferences]` 

Context items (knowledge bases and actions) this charter makes available.
Each sub-field is independently optional — omit to leave unchanged.
    
</dd>
</dl>

<dl>
<dd>

**variant_id:** `typing.Optional[EntityIdWithoutAgent]` 

The agent variant this patch is scoped to. While charters are versioned for the
agent, the patch is applied to the charter as this variant sees it and staged in
its working set rather than applied to the agent's live configuration, and a patch
that names no variant is rejected with `VARIANT_REQUIRED`. While they aren't, a
patch that names a variant is rejected. An unknown variant is a 404.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.charters.<a href="src/mavenagi/charters/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a charter and all of its descendants recursively.

The charter must be set to `INACTIVE` before it can be deleted. This prevents accidental
deletion of active charters. Descendant charters may be in any status — they will be
soft-deleted regardless.

Deleted charters are excluded from list results but can be retrieved by ID for archival purposes.

Deleted charters cannot be modified.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.charters.delete(
    charter_reference_id="cancellation-flow",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**charter_reference_id:** `str` — The reference ID of the charter to delete.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the charter to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**variant_reference_id:** `typing.Optional[str]` 

The reference ID of the agent variant this delete is scoped to. While charters are
versioned for the agent, the deletion is staged in that variant's working set
instead of being applied to the agent's live configuration, and a delete that names
no variant is rejected with `VARIANT_REQUIRED`.

While they aren't, omit this parameter to delete directly from the agent; naming a
variant then is rejected.
    
</dd>
</dl>

<dl>
<dd>

**variant_app_id:** `typing.Optional[str]` — The App ID of the agent variant named by `variantReferenceId`. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.charters.<a href="src/mavenagi/charters/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for charters matching the provided filters. Supports filtering by
referenced action IDs and knowledge base IDs to find charters that make
specific context items available.

Returns both ACTIVE and INACTIVE charters (DELETED charters are excluded). Each result is a
summary without `description`, `manual`, `references` or `userRank`; read those with `get`.

Results are ordered by the `sort` field (defaults to CreatedAt). Use `sortDesc`
to control direction (defaults to descending). An empty filter list is
equivalent to omitting the field (no filter applied).

Pagination is limited to the first 10,000 matching charters: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.charters.search(
    page=0,
    size=20,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[CharterSearchField]` 
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[CharterSearchFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.charters.<a href="src/mavenagi/charters/client.py">get_ancestors</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Return a flat list containing the specified charter and all of its ancestors
up to the root. Useful for rendering tree context around search results.

Each entry is a full charter, so an ancestor's references and precondition are
readable without a follow-up request per level.

The list is always finite: charter hierarchies are acyclic, so a charter is never its own
ancestor and the walk to the root terminates.

Returns 404 if the charter does not exist or is deleted.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.charters.get_ancestors(
    charter_reference_id="cancellation-step-1",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**charter_reference_id:** `str` — The reference ID of the charter. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the charter. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**variant_reference_id:** `typing.Optional[str]` 

The agent variant reference ID to read the ancestors through. Its staged edits are
included: a charter with a staged edit is read at that edit, a charter created in the
variant is included, and a charter deleted in the variant, whether the delete is
staged or already in its snapshot, is a 404, as is one the variant doesn't carry. If
not provided, the request is rejected with `VARIANT_REQUIRED` while charters are
versioned for the agent, and otherwise reads through the agent's single variant, as
its snapshot has it, or the published charters while variant reads are off.
    
</dd>
</dl>

<dl>
<dd>

**variant_app_id:** `typing.Optional[str]` — The App ID of the agent variant reference. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.charters.<a href="src/mavenagi/charters/client.py">list_children</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Batch fetch direct children of the specified parent charters. Returns one
group per requested parent in the same order as parentIds, with grandchild
IDs populated on each child for expandability signals.

Pass an empty parentIds list to fetch all root-level charters for the agent.
Intended to be used for easy BFS traversal, though calling with parents
at mixed levels are allowed. Roots and specific parents cannot be mixed
in one request.

DELETED charters are never returned.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.charters.list_children(
    parent_ids=[],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**parent_ids:** `typing.Sequence[EntityId]` 

Parents whose direct children to return. Pass an empty list to fetch root
charters for the agent. Roots and specific parents cannot be mixed in one request.
Maximum 50 parent IDs per request.
    
</dd>
</dl>

<dl>
<dd>

**variant_id:** `typing.Optional[EntityIdWithoutAgent]` 

List the charters as this agent variant sees them, parents and children alike. Its staged
edits are included: a charter with a staged edit is read at that edit, a charter created
in the variant is included, and a charter deleted in the variant, whether the delete is
staged or already in its snapshot, is left out; naming one as a parent is rejected with a
400. A parent the variant doesn't carry has no children. If not provided, the request is rejected with `VARIANT_REQUIRED` while charters
are versioned for the agent, and otherwise reads through the agent's single variant, as
its snapshot has it, or the published charters while variant reads are off.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## ConversationKickoffs
<details><summary><code>client.conversation_kickoffs.<a href="src/mavenagi/conversation_kickoffs/client.py">create_or_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Register or update one of the calling app's Conversation Kickoffs for this agent. An app may
hold multiple independent installs, and any number of an agent's kickoffs may run at once.

A newly installed kickoff starts inactive, so installing one never changes an agent's
behaviour on its own. Updating an existing one rewrites its name and description and leaves
its status alone, so re-registering on every install refresh never deactivates a kickoff
that is already live. Use the capability APIs to activate it, and to read, search or delete
it afterwards.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation_kickoffs.create_or_update(
    kickoff_id=EntityIdBase(
        reference_id="greet-returning-customer",
    ),
    name="Greet returning customer",
    description="Looks up the customer's open orders before the agent's first reply",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**kickoff_id:** `EntityIdBase` 

ID that uniquely identifies this Conversation Kickoff. Must be unique within the
calling app.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The kickoff's display name, shown to whoever manages the agent.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — What the kickoff does, shown to whoever manages the agent.
    
</dd>
</dl>

<dl>
<dd>

**function_binding:** `typing.Optional[FunctionVersionBinding]` 

The Function version to bind this kickoff to. A bound kickoff runs exactly this
version. Omitting it keeps the kickoff's existing binding.

Bind a Function only to a kickoff that your own app created, for example through Agent
Designer or the Maven MCP server. An installed app registers its kickoffs again on every
install and update, which replaces what it set, so a kickoff it owns can stop matching the
Function. To run new code in place of such a kickoff, create a new kickoff owned by your app
and bind that. The Function itself can belong to any app.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation_kickoffs.<a href="src/mavenagi/conversation_kickoffs/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a Conversation Kickoff's Function binding: bind it to another version of its
Function, such as a newer release or an earlier one, or unbind it.

The `appId` field can be provided to update a kickoff owned by a different app. All other
fields overwrite the existing value only if provided.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation_kickoffs.patch(
    kickoff_reference_id="kickoffReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**kickoff_reference_id:** `str` — The reference ID of the Conversation Kickoff to patch.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the kickoff to patch. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**function_binding:** `typing.Optional[FunctionVersionBinding]` 

The Function version to bind this kickoff to. A null value unbinds it, so the app's
own handler runs it again.

Bind a Function only to a kickoff that your own app created, for example through Agent
Designer or the Maven MCP server. An installed app registers its kickoffs again on every
install and update, which replaces what it set, so a kickoff it owns can stop matching the
Function. To run new code in place of such a kickoff, create a new kickoff owned by your app
and bind that. The Function itself can belong to any app.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Conversation
<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">initialize</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Initialize a new conversation.
Only required if the ask request wishes to supply conversation level data or when syncing to external systems.

Conversations can not be modified using this API. If the conversation already exists then the existing conversation will be returned.

The conversation belongs to the calling app. Whether it is a simulation is fixed here, when it is created: pass
`simulationContext` to make it one.

After initialization,
- metadata can be changed using the `updateConversationMetadata` API.
- messages can be added to the conversation with the `appendNewMessages`, `askSync` or `ask` APIs.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import (
    EntityIdBase,
    EntityIdWithoutAgent,
    SimulationActionBehavior_CallApp,
    SimulationActionBehavior_FixedResponse,
    SimulationActionMock,
    SimulationContext,
)

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.initialize(
    conversation_id=EntityIdBase(
        reference_id="simulation-0",
    ),
    simulation_context=SimulationContext(
        action_mocks=[
            SimulationActionMock(
                action_id=EntityIdWithoutAgent(
                    type="ACTION",
                    app_id="my-app",
                    reference_id="refund-order",
                ),
                behavior=SimulationActionBehavior_FixedResponse(
                    response="Refunded order {{orderId}}",
                ),
            ),
            SimulationActionMock(
                action_id=EntityIdWithoutAgent(
                    type="ACTION",
                    app_id="my-app",
                    reference_id="get-order-status",
                ),
                behavior=SimulationActionBehavior_FixedResponse(
                    status="ERROR",
                    response="Order {{orderId}} was not found",
                    error_message="No order with ID {{orderId}}",
                ),
            ),
        ],
        default_action_behavior=SimulationActionBehavior_CallApp(),
    ),
    messages=[],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation_id:** `EntityIdBase` — An externally supplied ID to uniquely identify this conversation
    
</dd>
</dl>

<dl>
<dd>

**messages:** `typing.Sequence[ConversationMessageRequest]` — The messages in the conversation
    
</dd>
</dl>

<dl>
<dd>

**simulation_context:** `typing.Optional[SimulationContext]` 

Additional context used for simulation runs. When provided, this conversation will be treated as a simulation and
may only be created by apps with the appropriate permission. Simulation conversations are excluded from normal
search results unless explicitly included via the `simulationFilter` field. It applies only when the conversation
is created: initializing an existing conversation with it does not turn that conversation into a simulation.
    
</dd>
</dl>

<dl>
<dd>

**subject:** `typing.Optional[str]` — The subject of the conversation
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — The url of the conversation
    
</dd>
</dl>

<dl>
<dd>

**created_at:** `typing.Optional[dt.datetime]` — The date and time the conversation was created
    
</dd>
</dl>

<dl>
<dd>

**updated_at:** `typing.Optional[dt.datetime]` — The date and time the conversation was last updated
    
</dd>
</dl>

<dl>
<dd>

**spawned_from_conversation_id:** `typing.Optional[EntityId]` 

The unique identifier of the conversation this new conversation was spawned from, if applicable.

Setting this also gives the new conversation access to the context it branched from: when the bot
answers, the transcript of the spawned-from conversation (and of the conversations that one was
spawned from, in turn) is merged into the prompt ahead of this conversation's own messages. Each
ancestor is truncated at the point the spawn happened, so messages it receives afterwards are not
included.

The referenced conversation must belong to the same agent. Because the merged transcript is read
back to the end user, only set this to a conversation the current user is entitled to see.
    
</dd>
</dl>

<dl>
<dd>

**audience:** `typing.Optional[ConversationAudience]` 

Who the conversation is for. Omit this field or send `allUsers` for a conversation that any of
the agent's users may take part in. Send `users` to restrict the conversation to the listed users.
A `USER` message from any other user, sent through `ask`, `askSync`, `askStream`, `appendNewMessages` or
this request's `messages` when this request creates the conversation, is rejected with a 400.
Initializing an existing conversation saves none of its `messages`.

The audience is set when the conversation is created and cannot be changed. Initializing an
existing conversation leaves its audience unchanged.
    
</dd>
</dl>

<dl>
<dd>

**response_config:** `typing.Optional[ResponseConfig]` — Optional configurations for responses to this conversation
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.Set[str]]` — The tags of the conversation. Used for filtering in Agent Designer.
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Optional[typing.Dict[str, str]]` 

Set of 16 key-value pairs that can be attached to an object. This can be useful for storing
additional information about the object in a structured format, and querying for objects
via API or the dashboard.

Keys are strings with a maximum length of 500 characters. Values are strings with a maximum
length of 512 characters.

The metadata of the conversation supplied by the app which created the conversation.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable conversation fields.

The `appId` field can be provided to update a conversation owned by a different app.
All other fields will overwrite the existing value on the conversation only if provided.

A closed conversation (`open` set to false) cannot be reopened: a patch setting `open` to true
returns a 400. Its other fields can still be patched.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.patch(
    conversation_id="conversation-0",
    llm_enabled=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation_id:** `str` — The ID of the conversation to patch
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the conversation to patch. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**open:** `typing.Optional[bool]` — Whether the conversation is open. Set it to false to close the conversation, which records a `CONVERSATION_CLOSED` system event. Closing is final: a closed conversation cannot be reopened and takes no new questions, form submissions, messages or metadata. It can still be read, deleted, and patched otherwise, for example to add attachments. For a conversation with the `ASYNC` capability, only an open conversation can receive asynchronous messages. Close a conversation only after its ask calls have returned. An answer still being generated when the conversation closes is saved anyway, and the `CONVERSATION_CLOSED` event can then go out before that answer is in the conversation's data.
    
</dd>
</dl>

<dl>
<dd>

**llm_enabled:** `typing.Optional[bool]` — Whether the LLM is enabled for this conversation.
    
</dd>
</dl>

<dl>
<dd>

**attachments:** `typing.Optional[typing.Sequence[AttachmentRequest]]` — A list of attachments to add to the conversation. Attachments can only be appended. Removal is not allowed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a conversation with its messages. Search results have no messages, so get each
conversation you need to review before you say why the agent answered as it did.

<Note>**Required permission:** `read:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.get(
    conversation_id="conversationId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation_id:** `str` — The ID of the conversation to get
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the conversation to get. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**translation_language:** `typing.Optional[str]` — The language to translate the conversation analysis into
    
</dd>
</dl>

<dl>
<dd>

**include_logic:** `typing.Optional[bool]` — Whether to return `logic` on each message. Defaults to `true`. Pass `false` to leave it out, which makes the response much smaller. On a bot message, its `knowledge` item lists the documents the agent reviewed and used, including ones without a URL that `metadata.sources` leaves out. On a user message, its `piiRedactions` lists the parts of the text that PII redaction masked and the category that matched each, so keep the default when you need to say why a message shows as masked.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Wipes the user content from a conversation.
The conversation and its ID still exist afterwards, and so does its non-content data, so it still counts in metrics.
The conversation is sealed against further writes as soon as this call returns: adding or changing messages fails with `409 Conflict`, and so does deleting it again once the wipe has finished.
The call answers `202 Accepted` and the wipe finishes on its own shortly after. Until it does, getting or searching the conversation can still return its original message text.

Simulation conversations will no longer be visible in search results nor metrics.
Non-simulation conversations remain visible; they cannot be fully removed from the system.

<Warning>This is a destructive operation and cannot be undone. <br/><br/>
What is wiped: the conversation's `subject` and `analysis.agentResponse` are cleared, and `analysis.userRequest` is replaced with `reason`.
Every message's text, from the user and the agent alike, is replaced with `reason`, and its attachments and attachment warnings, follow-up questions, backend LLM prompt and history, the data actions returned, and action arguments are cleared.
Evaluation results for the conversation are deleted, the payloads recorded on its trigger and action executions are cleared, and the message recorded on each of its Conversation Kickoff executions is cleared. <br/><br/>
What is kept: the conversation's metadata, each message's charts, structured answer and app-supplied metadata, the conversation's intelligent field values, its feedback and events, and the users who took part. To wipe a user's data, use `DELETE /users/{userId}` or `DELETE /agentusers/{agentUserId}`.</Warning>

<Note>**Required permission:** `delete:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.delete(
    conversation_id="conversation-0",
    reason="GDPR deletion request 1234.",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation_id:** `str` — The ID of the conversation to delete
    
</dd>
</dl>

<dl>
<dd>

**reason:** `str` — The reason for deleting the conversation. It replaces the text of every message in the conversation, and the conversation's `analysis.userRequest`.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the conversation to delete. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">append_new_messages</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Append messages to an existing conversation. The conversation must be initialized first. If a message with the same ID already exists, it will be ignored. Messages do not allow modification.

A closed conversation (`open` set to false) takes no new messages and returns a 400.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase
from mavenagi.conversation import ConversationMessageRequest

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.append_new_messages(
    conversation_id="conversationId",
    request=[
        ConversationMessageRequest(
            conversation_message_id=EntityIdBase(
                reference_id="x",
            ),
            user_id=EntityIdBase(
                reference_id="x",
            ),
            text="text",
            user_message_type="USER",
        ),
        ConversationMessageRequest(
            conversation_message_id=EntityIdBase(
                reference_id="x",
            ),
            user_id=EntityIdBase(
                reference_id="x",
            ),
            text="text",
            user_message_type="USER",
        ),
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation_id:** `str` — The ID of the conversation to append messages to
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Sequence[ConversationMessageRequest]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">ask</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated: use `askSync`, which takes the same request and returns only the agent's reply instead of the
whole conversation.

Get an answer from Maven for a given user question. If the user question or its answer already exists,
they will be reused and will not be updated. Messages do not allow modification once generated.

If no conversation with this ID exists for the calling app, `ask` creates one, and it is live, not a simulation:
its actions run against real systems. To test without acting on real systems, call `initialize` first with a
`simulationContext` whose `defaultActionBehavior` is a `fixedResponse`. The lookup uses the calling app only, so
the ID of a conversation another app created starts a new conversation under the calling app rather than
continuing that one.

The response leaves out each message's `logic`. Its `summary` and `analysis` are calculated on a delay, so they
may not reflect this answer yet (for example `summary.matchedCharterIds` or `analysis.intelligentFieldValues`);
read them later with `get`.

A closed conversation (`open` set to false) takes no new questions and returns a 400.

Concurrency Behavior:
- If another API call is made for the same user question while a response is mid-stream, partial answers may be returned.
- The second caller will receive a truncated or partial response depending on where the first stream is in its processing. The first caller's stream will remain unaffected and continue delivering the full response.

Known Limitation:
- The API does not currently expose metadata indicating whether a response or message is incomplete. This will be addressed in a future update.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import AttachmentRequest, EntityIdBase

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.ask(
    conversation_id="conversation-0",
    conversation_message_id=EntityIdBase(
        reference_id="message-0",
    ),
    user_id=EntityIdBase(
        reference_id="user-0",
    ),
    text="How do I reset my password?",
    attachments=[
        AttachmentRequest(
            type="image/png",
            content="iVBORw0KGgo...",
        )
    ],
    transient_data={"userToken": "abcdef123", "queryApiKey": "foobar456"},
    timezone="America/New_York",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation_id:** `str` — The ID of a new or existing conversation to use as context for the question
    
</dd>
</dl>

<dl>
<dd>

**conversation_message_id:** `EntityIdBase` — Externally supplied ID to uniquely identify this message within the conversation. If a message with this ID already exists it will be reused and will not be updated.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[EntityIdBase]` 

Externally supplied ID to uniquely identify the user that created this message. On a conversation
with a `users` audience, a `USER_MESSAGE` ask from a user outside it is rejected with a 400.

Required unless a person signed in through Maven for the token; otherwise, a missing `userId` is
a 400. With a token that a person signed in for, you can omit it, and the ask is then from that
person. In a simulation conversation, name a simulation user.
    
</dd>
</dl>

<dl>
<dd>

**text_format:** `typing.Optional[TextFormat]` 

What form the answer takes. Omit it for prose, or send `jsonSchema` to additionally get a
`BotObjectResponse` matching a schema you supply.

Set per ask and independent of `type`, so one conversation can mix prose and structured
rounds. Only the answer's form changes: knowledge, actions, charters and segments apply
the same way either way.

A structured answer accompanies the prose one rather than replacing it — the same round
produces both, so the conversation stays readable. On `ask_stream` the prose still streams
on `text` events as it always has, and the object arrives whole on a single `object` event
near the end.

Every answering round carries an object, including one where the agent asks a clarifying
question rather than answering. Shape the schema so it can say "not enough information"
— a populated object is not on its own evidence of a confident answer.

Two exceptions. A round that asks the user to *act* produces an action form from the
action rather than from an answer, so it carries no object; the round that answers after
the form is submitted does carry one. Leave the `FORMS` capability off if you need an
object on every round.

A round answered verbatim by a `STRICT_RETURN` charter also carries no object. That
charter's manual is returned exactly as written without consulting the agent, so there is
nothing to shape into the requested schema — the round returns the manual as `text` alone.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[AskType]` 

What prompts this assistant response. Omit (or send USER_MESSAGE) for a normal user
question — this is the backwards-compatible default. Use WELCOME for an agent-authored
opener, or PROACTIVE for a message the user did not prompt.
    
</dd>
</dl>

<dl>
<dd>

**text:** `typing.Optional[str]` 

For USER_MESSAGE (the default) this is the user's message, in the user's own words, and
is required. For WELCOME and PROACTIVE it is optional and, when provided, steers the
agent's response (a directive to the agent, not the user's own words). (Changed from
required to optional to support the non-user ask types — existing USER_MESSAGE callers
are unaffected.)
    
</dd>
</dl>

<dl>
<dd>

**attachments:** `typing.Optional[typing.Sequence[AttachmentRequest]]` 

The attachments to the message. Image and PDF attachments within the LLM's size limit are sent to the LLM as additional data.
Other attachments can be stored and downloaded from the API but are not sent to the LLM.
The bot message, as returned by `ask` or a conversation read, lists each attachment the LLM did not see in its `warnings`.
    
</dd>
</dl>

<dl>
<dd>

**transient_data:** `typing.Optional[typing.Dict[str, str]]` — Transient data which the Maven platform will not persist. This data will only be forwarded to actions taken by this ask request. For example, one may put in user tokens as transient data.
    
</dd>
</dl>

<dl>
<dd>

**timezone:** `typing.Optional[str]` — IANA timezone identifier (e.g. "America/New_York", "Europe/London") to be used for time-based operations in the conversation.
    
</dd>
</dl>

<dl>
<dd>

**app_metadata:** `typing.Optional[typing.Dict[str, str]]` 

Key-value metadata to persist on the user message created by this request. Unlike
`transientData` (which is never persisted) this is stored and returned when the message
is read back via the API or dashboard, and unlike user data it is not sent to the LLM.
Applied only when the message is first created — if `conversationMessageId` already
exists the message is reused and its metadata is not updated. Keys and values are strings
with a maximum length of 500 characters each.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">ask_sync</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an answer from Maven for a given user question, and return only the agent's reply to it. It takes the same
request as `ask`, which returns the whole conversation. If the user question or its answer already
exists, they will be reused and will not be updated.

If no conversation with this ID exists for the calling app, `askSync` creates one, and it is live, not a
simulation: its actions run against real systems. To test without acting on real systems, call `initialize`
first with a `simulationContext` whose `defaultActionBehavior` is a `fixedResponse`. The lookup uses only the calling
app. An ID from another app's conversation starts a new conversation under the calling app.

The reply has no `logic`. To read the `logic`, the `summary` or the `analysis`, call `get`.

A closed conversation (`open` set to false) takes no new questions and returns a 400. A conversation with
`llmEnabled` set to false records the question and returns a 400, since the agent writes no reply.

Concurrency Behavior:
- If another API call is made for the same user question while a response is mid-stream, partial answers may be returned.
- The second caller will receive a truncated or partial response depending on where the first stream is in its processing. The first caller's stream will remain unaffected and continue delivering the full response.

Known Limitation:
- The API does not currently expose metadata indicating whether a response or message is incomplete. This will be addressed in a future update.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import AttachmentRequest, EntityIdBase

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.ask_sync(
    conversation_id="conversation-0",
    conversation_message_id=EntityIdBase(
        reference_id="message-0",
    ),
    user_id=EntityIdBase(
        reference_id="user-0",
    ),
    text="How do I reset my password?",
    attachments=[
        AttachmentRequest(
            type="image/png",
            content="iVBORw0KGgo...",
        )
    ],
    transient_data={"userToken": "abcdef123", "queryApiKey": "foobar456"},
    timezone="America/New_York",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation_id:** `str` — The ID of a new or existing conversation to use as context for the question
    
</dd>
</dl>

<dl>
<dd>

**conversation_message_id:** `EntityIdBase` — Externally supplied ID to uniquely identify this message within the conversation. If a message with this ID already exists it will be reused and will not be updated.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[EntityIdBase]` 

Externally supplied ID to uniquely identify the user that created this message. On a conversation
with a `users` audience, a `USER_MESSAGE` ask from a user outside it is rejected with a 400.

Required unless a person signed in through Maven for the token; otherwise, a missing `userId` is
a 400. With a token that a person signed in for, you can omit it, and the ask is then from that
person. In a simulation conversation, name a simulation user.
    
</dd>
</dl>

<dl>
<dd>

**text_format:** `typing.Optional[TextFormat]` 

What form the answer takes. Omit it for prose, or send `jsonSchema` to additionally get a
`BotObjectResponse` matching a schema you supply.

Set per ask and independent of `type`, so one conversation can mix prose and structured
rounds. Only the answer's form changes: knowledge, actions, charters and segments apply
the same way either way.

A structured answer accompanies the prose one rather than replacing it — the same round
produces both, so the conversation stays readable. On `ask_stream` the prose still streams
on `text` events as it always has, and the object arrives whole on a single `object` event
near the end.

Every answering round carries an object, including one where the agent asks a clarifying
question rather than answering. Shape the schema so it can say "not enough information"
— a populated object is not on its own evidence of a confident answer.

Two exceptions. A round that asks the user to *act* produces an action form from the
action rather than from an answer, so it carries no object; the round that answers after
the form is submitted does carry one. Leave the `FORMS` capability off if you need an
object on every round.

A round answered verbatim by a `STRICT_RETURN` charter also carries no object. That
charter's manual is returned exactly as written without consulting the agent, so there is
nothing to shape into the requested schema — the round returns the manual as `text` alone.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[AskType]` 

What prompts this assistant response. Omit (or send USER_MESSAGE) for a normal user
question — this is the backwards-compatible default. Use WELCOME for an agent-authored
opener, or PROACTIVE for a message the user did not prompt.
    
</dd>
</dl>

<dl>
<dd>

**text:** `typing.Optional[str]` 

For USER_MESSAGE (the default) this is the user's message, in the user's own words, and
is required. For WELCOME and PROACTIVE it is optional and, when provided, steers the
agent's response (a directive to the agent, not the user's own words). (Changed from
required to optional to support the non-user ask types — existing USER_MESSAGE callers
are unaffected.)
    
</dd>
</dl>

<dl>
<dd>

**attachments:** `typing.Optional[typing.Sequence[AttachmentRequest]]` 

The attachments to the message. Image and PDF attachments within the LLM's size limit are sent to the LLM as additional data.
Other attachments can be stored and downloaded from the API but are not sent to the LLM.
The bot message, as returned by `ask` or a conversation read, lists each attachment the LLM did not see in its `warnings`.
    
</dd>
</dl>

<dl>
<dd>

**transient_data:** `typing.Optional[typing.Dict[str, str]]` — Transient data which the Maven platform will not persist. This data will only be forwarded to actions taken by this ask request. For example, one may put in user tokens as transient data.
    
</dd>
</dl>

<dl>
<dd>

**timezone:** `typing.Optional[str]` — IANA timezone identifier (e.g. "America/New_York", "Europe/London") to be used for time-based operations in the conversation.
    
</dd>
</dl>

<dl>
<dd>

**app_metadata:** `typing.Optional[typing.Dict[str, str]]` 

Key-value metadata to persist on the user message created by this request. Unlike
`transientData` (which is never persisted) this is stored and returned when the message
is read back via the API or dashboard, and unlike user data it is not sent to the LLM.
Applied only when the message is first created — if `conversationMessageId` already
exists the message is reused and its metadata is not updated. Keys and values are strings
with a maximum length of 500 characters each.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">ask_stream</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an answer from Maven for a given user question with a streaming response. The response will be sent as a stream of events.
The text portions of stream responses should be concatenated to form the full response text.
Action and metadata events should overwrite past data and do not need concatenation.

If no conversation with this ID exists for the calling app, `askStream` creates one, and it is live, not a
simulation: its actions run against real systems. To test without acting on real systems, call `initialize`
first with a `simulationContext` whose `defaultActionBehavior` is a `fixedResponse`. The lookup uses the calling
app only, so the ID of a conversation another app created starts a new conversation under the calling app rather
than continuing that one.

If the user question or its answer already exists, they will be reused and will not be updated.
Messages do not allow modification once generated.

A closed conversation (`open` set to false) takes no new questions and returns a 400.

Concurrency Behavior:
- If another API call is made for the same user question while a response is mid-stream, partial answers may be returned.
- The second caller will receive a truncated or partial response depending on where the first stream is in its processing. The first caller's stream will remain unaffected and continue delivering the full response.

Known Limitation:
- The API does not currently expose metadata indicating whether a response or message is incomplete. This will be addressed in a future update.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import AttachmentRequest, EntityIdBase

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
response = client.conversation.ask_stream(
    conversation_id="conversation-0",
    conversation_message_id=EntityIdBase(
        reference_id="message-0",
    ),
    user_id=EntityIdBase(
        reference_id="user-0",
    ),
    text="How do I reset my password?",
    attachments=[
        AttachmentRequest(
            type="image/png",
            content="iVBORw0KGgo...",
        )
    ],
    transient_data={"userToken": "abcdef123", "queryApiKey": "foobar456"},
    timezone="America/New_York",
)
for chunk in response.data:
    yield chunk

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation_id:** `str` — The ID of a new or existing conversation to use as context for the question
    
</dd>
</dl>

<dl>
<dd>

**conversation_message_id:** `EntityIdBase` — Externally supplied ID to uniquely identify this message within the conversation. If a message with this ID already exists it will be reused and will not be updated.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[EntityIdBase]` 

Externally supplied ID to uniquely identify the user that created this message. On a conversation
with a `users` audience, a `USER_MESSAGE` ask from a user outside it is rejected with a 400.

Required unless a person signed in through Maven for the token; otherwise, a missing `userId` is
a 400. With a token that a person signed in for, you can omit it, and the ask is then from that
person. In a simulation conversation, name a simulation user.
    
</dd>
</dl>

<dl>
<dd>

**text_format:** `typing.Optional[TextFormat]` 

What form the answer takes. Omit it for prose, or send `jsonSchema` to additionally get a
`BotObjectResponse` matching a schema you supply.

Set per ask and independent of `type`, so one conversation can mix prose and structured
rounds. Only the answer's form changes: knowledge, actions, charters and segments apply
the same way either way.

A structured answer accompanies the prose one rather than replacing it — the same round
produces both, so the conversation stays readable. On `ask_stream` the prose still streams
on `text` events as it always has, and the object arrives whole on a single `object` event
near the end.

Every answering round carries an object, including one where the agent asks a clarifying
question rather than answering. Shape the schema so it can say "not enough information"
— a populated object is not on its own evidence of a confident answer.

Two exceptions. A round that asks the user to *act* produces an action form from the
action rather than from an answer, so it carries no object; the round that answers after
the form is submitted does carry one. Leave the `FORMS` capability off if you need an
object on every round.

A round answered verbatim by a `STRICT_RETURN` charter also carries no object. That
charter's manual is returned exactly as written without consulting the agent, so there is
nothing to shape into the requested schema — the round returns the manual as `text` alone.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[AskType]` 

What prompts this assistant response. Omit (or send USER_MESSAGE) for a normal user
question — this is the backwards-compatible default. Use WELCOME for an agent-authored
opener, or PROACTIVE for a message the user did not prompt.
    
</dd>
</dl>

<dl>
<dd>

**text:** `typing.Optional[str]` 

For USER_MESSAGE (the default) this is the user's message, in the user's own words, and
is required. For WELCOME and PROACTIVE it is optional and, when provided, steers the
agent's response (a directive to the agent, not the user's own words). (Changed from
required to optional to support the non-user ask types — existing USER_MESSAGE callers
are unaffected.)
    
</dd>
</dl>

<dl>
<dd>

**attachments:** `typing.Optional[typing.Sequence[AttachmentRequest]]` 

The attachments to the message. Image and PDF attachments within the LLM's size limit are sent to the LLM as additional data.
Other attachments can be stored and downloaded from the API but are not sent to the LLM.
The bot message, as returned by `ask` or a conversation read, lists each attachment the LLM did not see in its `warnings`.
    
</dd>
</dl>

<dl>
<dd>

**transient_data:** `typing.Optional[typing.Dict[str, str]]` — Transient data which the Maven platform will not persist. This data will only be forwarded to actions taken by this ask request. For example, one may put in user tokens as transient data.
    
</dd>
</dl>

<dl>
<dd>

**timezone:** `typing.Optional[str]` — IANA timezone identifier (e.g. "America/New_York", "Europe/London") to be used for time-based operations in the conversation.
    
</dd>
</dl>

<dl>
<dd>

**app_metadata:** `typing.Optional[typing.Dict[str, str]]` 

Key-value metadata to persist on the user message created by this request. Unlike
`transientData` (which is never persisted) this is stored and returned when the message
is read back via the API or dashboard, and unlike user data it is not sent to the LLM.
Applied only when the message is first created — if `conversationMessageId` already
exists the message is reused and its metadata is not updated. Keys and values are strings
with a maximum length of 500 characters each.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">connect_voice</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

<Warning>**In development.** Voice calls are an early release. The protocols, limits and
behavior can change before general availability.</Warning>

For how calls work end to end, see [Voice Calls](/docs/api-reference/api-reference/conversation/voice).

Returns a credential that connects one voice call to a conversation. The caller speaks as `userId`, and the
agent answers by voice, in the same conversation that `ask`, `askSync` and `askStream` use.

It checks what `ask` checks. If no conversation with this ID exists for the calling app, `connectVoice` creates
one, as `ask` does. A closed conversation (`open` set to false) returns a 400. Voice and text conversations
stay apart: a call connects only to a new conversation, a conversation with no messages, or a conversation
that already had a call. Any other conversation returns a 400. A conversation with a `users`
audience takes calls only from its members. With a person's own token, `userId` is the person's own ID, as in
`ask`, and the call speaks as them.

Call this endpoint from your server and give `token` and `connectUrl` to the client that carries the audio.
Never send your app secret to a browser.

Connect before `expiresAt`. A token connects one call only. A call that is already connected keeps going
after `expiresAt`. A client that loses its connection asks your server for a new token and connects again.

Each protocol uses the token in its own way:
- **WEBRTC**: `connectUrl` is a WHIP endpoint (RFC 9725). POST your SDP offer to it with
  `Authorization: Bearer <token>` and `Content-Type: application/sdp`. The `201` response holds
  the SDP answer. To hang up, send `DELETE` to the URL in its `Location` header. To get the
  call's transcript and speech events, open a data channel with the label `events` in the offer.
  It carries the server messages of the realtime conversations WebSocket, except audio and marks.
- **WEBSOCKET**: `connectUrl` is a `wss://` URL. Open a WebSocket to it with the token in the
  `token` query parameter, because a browser cannot set headers on a WebSocket. Then send the
  messages of the realtime conversations WebSocket. The token works only once, so a URL that
  a log keeps cannot connect another call.
- **SIP**: `connectUrl` is a SIP URI. Send an INVITE to it with the token in the `X-Maven-Token`
  header.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.connect_voice(
    conversation_id="conversationId",
    protocol="WEBRTC",
    user_id=EntityIdBase(
        reference_id="x",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation_id:** `str` — The ID of a new or existing conversation to connect the call to
    
</dd>
</dl>

<dl>
<dd>

**protocol:** `VoiceProtocol` — The protocol the client uses to carry the call's audio.
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `EntityIdBase` 

The user who is calling, as `ask` takes it: a user of the calling app, or with a person's own
token, the person. Maven attributes the caller's turns to this user.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">categorize</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Set the agent's `categoryIntelligentFieldId` and read that intelligent field's value instead.

Uses an LLM flow to categorize the conversation.

Returns a 400 for new agents and for any agent with a `categoryIntelligentFieldId`. Their conversation categories come only from that intelligent field: read the field's value, or react to it changing with an `EVENT_CREATED` trigger on the `INTELLIGENT_FIELD_VALUE_CHANGED` system event.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.categorize(
    conversation_id="conversationId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation_id:** `str` — The ID of the conversation to categorize
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">create_feedback</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use the Create events API instead, which records feedback as a user event:
emit a `USER` event with an `eventName` of `BUTTON_CLICKED` for thumbs up/down or
`TEXT_INSERTED` for inserts.

Update feedback or create it if it doesn't exist.

Once the conversation has been deleted, the request can be refused with `409 Conflict`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.create_feedback(
    feedback_id=EntityIdBase(
        reference_id="feedback-0",
    ),
    user_id=EntityIdBase(
        reference_id="user-0",
    ),
    conversation_id=EntityIdBase(
        reference_id="conversation-0",
    ),
    conversation_message_id=EntityIdBase(
        reference_id="message-1",
    ),
    type="THUMBS_UP",
    text="Great answer!",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**feedback_id:** `EntityIdBase` — The ID that uniquely identifies this feedback
    
</dd>
</dl>

<dl>
<dd>

**conversation_id:** `EntityIdBase` — The ID that uniquely identifies the the conversation the feedback is about
    
</dd>
</dl>

<dl>
<dd>

**conversation_message_id:** `EntityIdBase` — The ID that uniquely identifies the message within the conversation the feedback is about
    
</dd>
</dl>

<dl>
<dd>

**type:** `FeedbackType` — The type of feedback
    
</dd>
</dl>

<dl>
<dd>

**user_id:** `typing.Optional[EntityIdBase]` — The ID of the user who is creating the feedback
    
</dd>
</dl>

<dl>
<dd>

**text:** `typing.Optional[str]` — The feedback text
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">submit_action_form</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Submit a filled out action form.
Action forms can not be submitted more than once, attempting to do so will result in an error.

Additionally, form submission is only allowed when the form is the last message in the conversation.
Forms should be disabled in surface UI if a conversation continues and they remain unsubmitted.

A form cannot be submitted on a closed conversation (`open` set to false): that returns a 400.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.submit_action_form(
    conversation_id="conversationId",
    action_form_id="actionFormId",
    parameters={"parameters": {"key": "value"}},
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation_id:** `str` — The ID of a conversation the form being submitted belongs to
    
</dd>
</dl>

<dl>
<dd>

**action_form_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `typing.Dict[str, ActionFormRequestParamValue]` — Map of parameter IDs to values provided by the user. All required action fields must be provided.
    
</dd>
</dl>

<dl>
<dd>

**transient_data:** `typing.Optional[typing.Dict[str, str]]` — Transient data which the Maven platform will not persist. It is forwarded to the submitted form's action and to any actions the agent runs in its response to the submission, whichever app owns each action. For example, one may put in user tokens as transient data.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">add_conversation_metadata</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaced by `updateConversationMetadata`.

Adds metadata to an existing conversation. If a metadata field already exists, it will be overwritten.

When a metadata size limit is enforced for the agent, each entry may be at most 8,192 bytes by default, counting the key and value together, plus one byte, in UTF-8. A larger entry returns a 400 that names the key.

A closed conversation (`open` set to false) takes no new metadata and returns a 400.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.add_conversation_metadata(
    conversation_id="conversationId",
    request={"string": "string"},
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation_id:** `str` — The ID of a conversation the metadata being added belongs to
    
</dd>
</dl>

<dl>
<dd>

**request:** `typing.Dict[str, str]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">update_conversation_metadata</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update metadata supplied by the calling application for an existing conversation.
Does not modify metadata saved by other apps.

The values are saved under the calling app, whichever app the conversation belongs to. For
example, a custom capability's writes go under the agent's default app. Read them back from
`allMetadata` of `get`, keyed by that app's ID. A Charter's conversation metadata rule reads
every app's metadata merged, and the conversation's own app wins when two apps set one key.

If a metadata field already exists for the calling app, it will be overwritten.
If it does not exist, it will be added. Will not remove metadata fields.

Returns all metadata saved by any app on the conversation.

A closed conversation (`open` set to false) takes no new metadata and returns a 400.

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.update_conversation_metadata(
    conversation_id="conversation-0",
    app_id="conversation-owning-app",
    values={"key": "newValue"},
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation_id:** `str` — The ID of the conversation to modify metadata for
    
</dd>
</dl>

<dl>
<dd>

**values:** `typing.Dict[str, str]` 

Set of 16 key-value pairs that can be attached to an object. This can be useful for storing
additional information about the object in a structured format, and querying for objects
via API or the dashboard.

Keys and values are strings with a maximum length of 500 characters.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the conversation to modify metadata for. If not provided the ID of the calling app will be used. It only finds the conversation; the values are always saved under the calling app.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search conversations. A result is a preview: it has the conversation's analysis but no
messages, so it does not show what the agent said or which knowledge and actions it used.
Before you say why the agent answered as it did, or suggest how to fix the agent, read each
conversation you draw on with `conversation.get`.

Simulations, such as conversations from the Simulator or a scenario run, are left out unless
`filter.simulationFilter` is `SIMULATIONS` or `ALL`.

To count conversations or follow a trend, use `analytics.getConversationTable` or
`analytics.getConversationChart`. They return only the numbers. Search returns each
conversation with its analysis and intelligent field values, so one page of 25 can be more
than 50,000 characters.

Pagination is limited to the first 10,000 matching conversations: `(page + 1) * size` must
not exceed 10,000, and a request beyond that is rejected with a 400. To read past the
10,000th result, use `searchCursor`.

`searchCursor` orders results by creation time and has no `sort` field. Its defaults differ
from `search` in two ways:
- Without `sort`, `search` returns the oldest conversations first. `searchCursor` returns the
  newest first unless `sortDesc` is `false`.
- Without a `filter`, `search` returns conversations of every `billable` value.
  `searchCursor` leaves out `INELIGIBLE` ones unless `filter.billable` includes it; a `resolutionStatus` filter replaces that default.

<Note>**Required permission:** `read:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[ConversationField]` 

Field to sort results by. `IntelligentField` and `IntelligentFields` are not supported
here - sorting conversations by an intelligent field value is not available. Intelligent fields can be filtered on via
`filter.intelligentFields`, and grouped or aggregated through the analytics APIs.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[ConversationFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">search_cursor</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search conversations using cursor pagination, which can read past the 10,000th result that
`search` cannot reach.

Results are ordered by conversation creation time. Start with no `cursor`, then pass each
response's `nextCursor` back unchanged until the response omits it. Keep every other field
identical for the whole traversal — changing the filter, size, or sort direction mid-way is
rejected rather than silently restarting you at the beginning.

If the server changes how it matches special characters in your tags, it rejects the
cursor with HTTP 400. Restart the search without the cursor.

`nextCursor` is the only reliable end-of-results signal. Do not stop early because a page
came back with fewer conversations than you asked for: that happens legitimately, and more
pages may still remain.

<Note>**Required permission:** `read:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.search_cursor()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**filter:** `typing.Optional[ConversationFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 200.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**cursor:** `typing.Optional[str]` 

Opaque cursor from the previous response's `nextCursor`, passed back unchanged. Omit it to
start a new traversal. Every other field must stay identical for the whole traversal;
changing one is rejected rather than silently restarting from the beginning. Cursors have
no expiry, but a cursor can still be rejected with a 400 if the server's signing key has
since been rotated out; if that happens, discard it and restart the traversal.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">export</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Export conversations to a CSV file.

This will output a summary of each conversation that matches the supplied filter. Only the first 10,000 matching conversations can be exported: `(page + 1) * size` must not exceed 10,000, and a request beyond that is rejected with a 400.

For most use cases it is recommended to use the `search` API instead and convert the JSON response to your desired format.
The CSV format may change over time and should not be relied upon by code consumers.

<Note>**Required permission:** `read:conversations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.export()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[ConversationField]` 

Field to sort results by. `IntelligentField` and `IntelligentFields` are not supported
here - sorting conversations by an intelligent field value is not available. Intelligent fields can be filtered on via
`filter.intelligentFields`, and grouped or aggregated through the analytics APIs.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[ConversationFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration. You can pass in configuration such as `chunk_size`, and more to customize the request and response.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.conversation.<a href="src/mavenagi/conversation/client.py">deliver_message</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deliver a message to a user or conversation.

Send `content` with `contentType: message` to deliver a message as written, or `contentType: ask`
to have the agent take a `WELCOME` or `PROACTIVE` turn and deliver its reply. Either way the app
that owns the conversation receives the message through its `handleMessage` hook, except on a live
voice call that takes messages (see below).

A closed conversation (`open` set to false) takes no new messages and returns a 400.

To reach a user rather than a known conversation, send `type: user`. The message goes to one of that
user's open conversations, chosen as described on `appIds`. The response's `conversationId` names the
conversation it went to.

<Warning>
Currently, messages can only be successfully delivered to conversations with the `ASYNC` capability, or
queued for a live voice call as described below.
Delivering to a user only reaches a conversation that already exists, unless `openConversation` is set
and one of the apps in `appIds` opens a new one.
</Warning>

<Note>
In development. On a live voice call connected with `connectVoice` that takes messages, an
`EXTERNAL_SYSTEM` message, a `HUMAN_AGENT` message or a `PROACTIVE` ask goes to the call and the response's
`status` is `QUEUED`. No `handleMessage` hook is called and no agent turn runs: the call's voice agent
learns an `EXTERNAL_SYSTEM` message, and passes a `HUMAN_AGENT` message on to the caller or acts on the ask
at its next natural moment. A delivery of the same `conversationMessageId` again is queued again only if
the call refused it or ended before it was taken. Otherwise a repeated message changes nothing: its `status`
is `QUEUED` until a call takes or fails it, and `DELIVERED` after a call took it. A repeated ask the call
took runs no agent turn.
</Note>

<Warning>
Retrying a delivery is not supported. Sending the same `conversationMessageId` again saves the message, or an
`ask`'s reply, only once in a conversation, but calls the app's `handleMessage` hook again each time. With
`type: user`, a repeat can also go to a different conversation if the user's conversations changed in between,
so the message is saved and delivered twice.
</Warning>

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase, EntityIdWithoutAgent
from mavenagi.conversation import DeliverContent_Ask, DeliverMessageRequest_User

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.conversation.deliver_message(
    request=DeliverMessageRequest_User(
        user_id=EntityIdWithoutAgent(
            type="USER",
            app_id="shop-app",
            reference_id="customer-42",
        ),
        app_ids=["chat-app", "email-app"],
        content=DeliverContent_Ask(
            conversation_message_id=EntityIdBase(
                reference_id="message-2",
            ),
            user_id=EntityIdBase(
                reference_id="system-orders",
            ),
            type="PROACTIVE",
            text="Tell the user their order has shipped.",
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `DeliverMessageRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Customers
<details><summary><code>client.customers.<a href="src/mavenagi/customers/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search customers of an agent.

Pagination is limited to the first 10,000 matching customers: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.customers.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[CustomerField]` — The field to sort by, defaults to created timestamp
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[CustomerFilter]` — The filter to apply to the customers.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customers.<a href="src/mavenagi/customers/client.py">create_or_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a customer of an agent or create it if it doesn't exist. In case of an update, fields not provided (e.g., description, status) will be preserved.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.customers.create_or_update(
    customer_id=EntityIdBase(
        reference_id="acme",
    ),
    name="Acme Corporation",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**customer_id:** `EntityIdBase` — ID that uniquely identifies this customer
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customers.<a href="src/mavenagi/customers/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a customer by its supplied ID

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.customers.get(
    customer_reference_id="acme",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**customer_reference_id:** `str` — The reference ID of the customer to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the customer to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.customers.<a href="src/mavenagi/customers/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable customer fields

The `appId` field can be provided to update a customer owned by a different app.
All other fields will overwrite the existing value on the customer only if provided.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.customers.patch(
    customer_reference_id="customerReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**customer_reference_id:** `str` — The reference ID of the customer to update. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the customer to update. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the customer.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — The description of the customer.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[CustomerStatus]` 

Whether or not the customer is in active use.

Only active customers will be available for agent interactions.
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Optional[typing.Dict[str, str]]` 

Set of 16 key-value pairs that can be attached to an object. This can be useful for storing
additional information about the object in a structured format, and querying for objects
via API or the dashboard.

Keys are strings with a maximum length of 64 characters. Values are strings with a maximum
length of 512 characters.

If not provided, the existing metadata will be preserved.
    
</dd>
</dl>

<dl>
<dd>

**assignees:** `typing.Optional[typing.Set[str]]` — Set of agent user IDs to assign to this customer. If provided, replaces all existing assignees.
    
</dd>
</dl>

<dl>
<dd>

**members:** `typing.Optional[typing.Set[str]]` — Set of agent user IDs who are members of this customer. If provided, replaces all existing members.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Events
<details><summary><code>client.events.<a href="src/mavenagi/events/client.py">create</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new event. Events are immutable, so a create that reuses the `referenceId` of an
existing event in the same app is rejected with a 409 and leaves that event unchanged.

Once a conversation has been deleted, an event that references it, or one of its messages,
can be refused with a `409 Conflict`.

Keep the event's `id.referenceId` to 191 characters or fewer. A longer one can make the
event's ID too long to store, and the create is then rejected with a 400.

<Note>**Required permission:** `ask:agent`. An event with `executionMode: SIMULATION` also needs `create:simulations`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import (
    EntityIdBase,
    EventRequest_UserEvent,
    EventUserInfoBase,
)

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.events.create(
    request=EventRequest_UserEvent(
        id=EntityIdBase(
            reference_id="x",
        ),
        event_name="BUTTON_CLICKED",
        user_info=EventUserInfoBase(
            id=EntityIdBase(
                reference_id="x",
            ),
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `EventRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.events.<a href="src/mavenagi/events/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search events.

Called without an agent (an empty `X-Agent-Id`), it searches the organization's own events
instead: those that belong to the organization and to none of its agents, never its agents'
events. Filters that only user or agent events can match (`userEventNames`, `agentUserIds`,
`legacyFeedbackTypes`, `hasEventText: true`) match none of them. `references` may name only
the organization's agents, by the IDs the agents API returns, and finds the events that
reference them, such as an agent's `AGENT_CREATED`. Any other reference is rejected with a
400.

Pagination is limited to the first 10,000 matching events: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:events`. Called without an agent (an empty `X-Agent-Id`), it needs `read:organization` instead.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.events.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[EventField]` 
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[EventFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.events.<a href="src/mavenagi/events/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of a specific Event item by its ID.

Called without an agent (an empty `X-Agent-Id`), it gets one of the organization's own events
instead, never one of its agents' events.

<Note>**Required permission:** `read:events`. Called without an agent (an empty `X-Agent-Id`), it needs `read:organization` instead.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.events.get(
    event_id="eventId",
    app_id="appId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**event_id:** `str` — The ID of the Event to get.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `str` — The App ID of the Event to retrieve
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.events.<a href="src/mavenagi/events/client.py">export</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Export events to a CSV file.

This will output a summary of each event that matches the supplied filter. Only the first 10,000 matching events can be exported: `(page + 1) * size` must not exceed 10,000, and a request beyond that is rejected with a 400. For most use cases it is recommended to use the search API instead and convert the JSON response to your desired format. The CSV format may change over time and should not be relied upon by code consumers. The CSV's `createdBy` column is the display name of the user the event is about, not the event's `createdBy`, which names who recorded it.

<Note>**Required permission:** `read:events`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.events.export()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[EventField]` 
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[EventFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration. You can pass in configuration such as `chunk_size`, and more to customize the request and response.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Functions
<details><summary><code>client.functions.<a href="src/mavenagi/functions/client.py">create_or_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create or update a function in the app named by `functionId.appId`. The `X-Organization-Id`
organization must be the app's owning organization. A new function has no versions until one
is created.

So the app can't be one you only installed, or one that calls on your behalf, such as the
Maven MCP server's own app `mcp`: naming one returns 404. Put an agent's functions in its
own app, which `apps.search` lists and whose ID usually ends in `-default`.

The call is idempotent: a function with this ID is returned unchanged, and a request naming a
different `functionType` than the function's is a 409. When no function has this ID,
including when one with this ID was deleted, a new function is created with no versions and
no published version. Reusing a deleted function's ID keeps its `functionType`: a request
naming another type is a 409.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdWithoutAgent

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.functions.create_or_update(
    function_id=EntityIdWithoutAgent(
        reference_id="get-balance",
        type="FUNCTION",
        app_id="my-billing-system",
    ),
    function_type="ACTION",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**function_id:** `EntityIdWithoutAgent` 

ID that uniquely identifies this function. `appId` names the app that owns the function;
the `X-Organization-Id` organization must be the app's owning organization. `type` must
be `FUNCTION`.
    
</dd>
</dl>

<dl>
<dd>

**function_type:** `FunctionType` 

What the function is written to run as. It cannot change, so a request naming a different
type for an existing function is rejected.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/mavenagi/functions/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a function by its reference ID. A deleted function returns 404. Only the app's owning
organization, named by `X-Organization-Id`, can read it; any other organization gets 404,
including one that has the app installed.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.functions.get(
    function_reference_id="get-balance",
    app_id="my-billing-system",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**function_reference_id:** `str` — The reference ID of the function to get.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the function to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/mavenagi/functions/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Set a function's status to ACTIVE or INACTIVE. An INACTIVE function can still be read, and
capabilities pinned to its versions keep running them, but no version can be created or
published for it until it is ACTIVE again. DELETED is rejected; use `delete` instead.

A function that a capability still uses can't be made INACTIVE, and the request is rejected
with 409. The `X-Organization-Id` organization must be the app's owning organization.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.functions.patch(
    function_reference_id="get-balance",
    app_id="my-billing-system",
    status="ACTIVE",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**function_reference_id:** `str` — The reference ID of the function to update.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the function to update. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[FunctionStatus]` 

The function's new status, ACTIVE or INACTIVE. Omit to leave it unchanged. DELETED is
rejected; use `delete` instead.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/mavenagi/functions/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a function and return it as it was before the delete. Afterwards `get` returns 404
for its ID, search leaves it out, and deleting it again returns 404. `createOrUpdate` with
its ID creates a new function that shares none of its versions. Capabilities pinned to its
versions keep running them. A function that a capability still uses can't be deleted, and
the request is rejected with 409. The `X-Organization-Id` organization must be the app's
owning organization.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.functions.delete(
    function_reference_id="get-balance",
    app_id="my-billing-system",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**function_reference_id:** `str` — The reference ID of the function to delete.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the function to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/mavenagi/functions/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the functions belonging to an app, newest first by default. Only ACTIVE functions
are returned unless `statuses` says otherwise, and deleted functions are never returned.
Only the app's owning organization, named by `X-Organization-Id`, can search them; any
other organization gets 404.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.functions.search(
    app_id="my-billing-system",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID whose functions to search. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**statuses:** `typing.Optional[typing.Sequence[FunctionStatus]]` 

Only return functions in one of these statuses. Omitted or empty means ACTIVE only.
Deleted functions are never searchable, so `DELETED` is rejected rather than matching
nothing.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/mavenagi/functions/client.py">create_version</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deploy a new immutable version from the code and parameters given. A function's first version
is published; later versions are drafts until `publish` selects one. A deleted function
returns 404, and an INACTIVE one returns 400. The `X-Organization-Id` organization must be
the app's owning organization.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.functions.create_version(
    function_reference_id="get-balance",
    app_id="my-billing-system",
    code="export default async ({params}) => ({balance: 42, accountId: params.accountId})",
    parameters={"accountId": "STRING"},
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**function_reference_id:** `str` — The reference ID of the function to add a version to.
    
</dd>
</dl>

<dl>
<dd>

**code:** `str` 

The function's source code, a JavaScript or TypeScript module. Maven calls its default
export with one object: `params` holds the values for the function's parameters,
`settings` holds the installation settings of the function's app on the agent, and
`context` holds `organizationId`, `agentId` and what the capability runs in, such as
the conversation. The value the default export returns is the function's result.
See [Writing the code](/docs/documentation/app-development/custom-capabilities#writing-the-code).
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `typing.Dict[str, FunctionParameterType]` — The function's input parameters, keyed by name, each with its JSON type.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the function. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/mavenagi/functions/client.py">get_version</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a version, including its code, drafts included. A deleted function's versions are not
reachable here and return 404. Only the app's owning organization, named by
`X-Organization-Id`, can read it; any other organization gets 404.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.functions.get_version(
    function_reference_id="get-balance",
    version_reference_id="functionversion_k3x9q2m7p1v8w4z6",
    app_id="my-billing-system",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**function_reference_id:** `str` — The reference ID of the function.
    
</dd>
</dl>

<dl>
<dd>

**version_reference_id:** `str` — The reference ID of the version to get.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the function. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/mavenagi/functions/client.py">search_versions</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List a function's versions without their code, newest first by default, drafts included. A
deleted function returns 404. Only the app's owning organization, named by
`X-Organization-Id`, can list them; any other organization gets 404.

<Note>**Required permission:** `read:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.functions.search_versions(
    function_reference_id="get-balance",
    app_id="my-billing-system",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**function_reference_id:** `str` — The reference ID of the function whose versions to list.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the function. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/mavenagi/functions/client.py">publish</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Release a version and make it the function's published version, which new
installations use. Capabilities keep running the version they are pinned to. A deleted
function returns 404, and an INACTIVE one returns 400. The `X-Organization-Id` organization
must be the app's owning organization.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdWithoutAgent

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.functions.publish(
    function_reference_id="get-balance",
    app_id="my-billing-system",
    version_id=EntityIdWithoutAgent(
        reference_id="functionversion_k3x9q2m7p1v8w4z6",
        type="FUNCTION_VERSION",
        app_id="my-billing-system",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**function_reference_id:** `str` — The reference ID of the function to publish.
    
</dd>
</dl>

<dl>
<dd>

**version_id:** `EntityIdWithoutAgent` 

The ID of the version to publish. It must be a version of the function in the path, under
the same app (`versionId.appId` is the function's app); any other version returns 404. A
version whose deployment is still in progress returns 400.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the function to publish. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**expected_latest_version_id:** `typing.Optional[EntityIdWithoutAgent]` 

When set, the version is published only while this is still the function's newest version,
deployed or not (the owner's `latestVersionId`). If a newer version has been created since,
the request returns 409 Conflict.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.functions.<a href="src/mavenagi/functions/client.py">execute</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Invoke a version with caller-supplied parameters, so a draft can be exercised before it is
published. Only the app's owning organization, named by `X-Organization-Id`, can execute it;
any other organization gets 404, including one that has the app installed. The app must be
installed on the `X-Agent-Id` agent, which is required, and the run uses that installation's
settings; otherwise the request returns 404. A preinstalled app runs with empty settings on
an agent where it has no installation. A deleted function returns 404, though capabilities
pinned to its versions keep running them, and a version that is not deployed returns 400. A
parameter the version does not declare, or a value whose JSON type differs from the declared
one, returns 400 before the function runs. An error thrown by the function's own code is
returned with status ERROR and its message in `errorMessage`.

<Note>**Required permission:** `edit:apps`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.functions.execute(
    function_reference_id="get-balance",
    app_id="my-billing-system",
    parameters={"accountId": "acct_123"},
    context={"conversationId": "conversation_123"},
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**function_reference_id:** `str` — The reference ID of the function to execute.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the function to execute. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**version_id:** `typing.Optional[EntityIdWithoutAgent]` 

The ID of the version to invoke. Defaults to the function's `latestVersionId`; a function
with no version returns 404.
    
</dd>
</dl>

<dl>
<dd>

**parameters:** `typing.Optional[typing.Dict[str, typing.Optional[typing.Any]]]` 

The values to pass to the function, keyed by parameter name. Each must be a declared
parameter of the version and match its type; any may be omitted. Defaults to no values.
    
</dd>
</dl>

<dl>
<dd>

**context:** `typing.Optional[typing.Dict[str, typing.Optional[typing.Any]]]` 

The context the function receives, such as `conversationId`, `user` or `transientData`.
`organizationId` and `agentId` always come from the `X-Organization-Id` and `X-Agent-Id`
headers and replace any values given here.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Inbox
<details><summary><code>client.inbox.<a href="src/mavenagi/inbox/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a paginated list of inbox items for an agent.

Pagination is limited to the first 10,000 matching inbox items: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:agents`. A search whose results include a Duplicate Documents item also needs `read:documents`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.inbox.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**filter:** `typing.Optional[InboxFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**sort_id:** `typing.Optional[str]` — The field to sort by, defaults to created timestamp
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inbox.<a href="src/mavenagi/inbox/client.py">create_or_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an inbox item or create it if it doesn't exist.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityId, EntityIdBase, ScopedEntity

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.inbox.create_or_update(
    inbox_item_id=EntityIdBase(
        reference_id="todo-item-1",
    ),
    status="OPEN",
    severity="HIGH",
    title="Todo Item",
    description="This is the first todo item.",
    metadata={"key": "value"},
    external_url="todo.com",
    references=[
        ScopedEntity(
            entity_id=EntityId(
                type="CONVERSATION_MESSAGE",
                app_id="app1",
                reference_id="msgRef1201",
                organization_id="acme",
                agent_id="support",
            ),
            scope_entity_id=EntityId(
                type="CONVERSATION",
                app_id="app1",
                reference_id="ref1200",
                organization_id="acme",
                agent_id="support",
            ),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**inbox_item_id:** `EntityIdBase` — ID that uniquely identifies this inbox item
    
</dd>
</dl>

<dl>
<dd>

**status:** `InboxItemStatus` — Status of the inbox item.
    
</dd>
</dl>

<dl>
<dd>

**severity:** `InboxItemSeverity` — Severity of the inbox item.
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Dict[str, str]` 

Set of 16 key-value pairs that can be attached to an object. This can be useful for storing
additional information about the object in a structured format, and querying for objects
via API or the dashboard.

Keys are strings with a maximum length of 64 characters. Values are strings with a maximum
length of 512 characters.
    
</dd>
</dl>

<dl>
<dd>

**title:** `str` — Title of the inbox item.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — Description of the inbox item.
    
</dd>
</dl>

<dl>
<dd>

**external_url:** `typing.Optional[str]` — An optional URL that can be associated with the inbox item.
    
</dd>
</dl>

<dl>
<dd>

**assignee:** `typing.Optional[ScopedEntity]` — An optional assignee for the inbox item.
    
</dd>
</dl>

<dl>
<dd>

**references:** `typing.Optional[typing.Sequence[ScopedEntity]]` — An optional list of references to other entities that are related to this inbox item.
    
</dd>
</dl>

<dl>
<dd>

**fixes:** `typing.Optional[typing.Sequence[InboxItemInstructionFix]]` — The ways to fix the problem, as instructions for an LLM. The list replaces the item's current fixes; leaving it out removes them. At most 10 fixes, each with a `name` of at most 100 characters and `instructions` of at most 10,000.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inbox.<a href="src/mavenagi/inbox/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable inbox item fields. Only supported for custom inbox items.

The `appId` field can be provided to update a inbox item owned by a different app.
All other fields will overwrite the existing value on the inbox item only if provided.

When the person finishes one of a custom item's `fixes`, set `status` to `USER_RESOLVED`.

<Note>**Required permission:** `edit:agents`. Patching a Duplicate Documents item also needs `read:documents`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.inbox.patch(
    inbox_item_id="custom-item-1",
    status="OPEN",
    metadata={"key": "value"},
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**inbox_item_id:** `str` — The ID of the inbox item to patch
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the inbox item to patch. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[InboxItemStatus]` — Status of the inbox item.
    
</dd>
</dl>

<dl>
<dd>

**severity:** `typing.Optional[InboxItemSeverity]` — Severity of the inbox item.
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Optional[typing.Dict[str, str]]` 

Set of 16 key-value pairs that can be attached to an object. This can be useful for storing
additional information about the object in a structured format, and querying for objects
via API or the dashboard.

Keys are strings with a maximum length of 64 characters. Values are strings with a maximum
length of 512 characters.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inbox.<a href="src/mavenagi/inbox/client.py">apply_tags</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update inbox item tag fields. All tags provided will overwrite the existing tags on the inbox item.

<Note>**Required permission:** `edit:agents`. Updating tags on a Missing Knowledge or Duplicate Documents item also needs `read:agents`, and on a Duplicate Documents item `read:documents` too.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.inbox.apply_tags(
    inbox_item_id="custom-item-1",
    tags={"tag1", "tag2"},
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**inbox_item_id:** `str` — The ID of the inbox item to add tags to.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Set[str]` — A set of tags associated with the inbox item that are used for filtering.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of a custom inbox item to patch tags for. For server-managed inbox items such as Missing Knowledge and Duplicate Documents, the appId field is not required and will be ignored.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inbox.<a href="src/mavenagi/inbox/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve details of a specific inbox item by its ID.

<Note>**Required permission:** `read:agents`. Getting a Duplicate Documents item also needs `read:documents`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.inbox.get(
    inbox_item_id="inboxItemId",
    app_id="appId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**inbox_item_id:** `str` — The ID of the inbox item to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `str` — The App ID of the inbox item to retrieve
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inbox.<a href="src/mavenagi/inbox/client.py">get_fix</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieve a suggested fix. Includes document information if the fix is a Missing Knowledge suggestion.

<Note>**Required permission:** `read:agents`. Getting a Duplicate Documents fix also needs `read:documents`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.inbox.get_fix(
    inbox_item_fix_id="inboxItemFixId",
    app_id="appId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**inbox_item_fix_id:** `str` — Unique identifier for the inbox fix.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `str` — The App ID of the inbox item fix to retrieve
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inbox.<a href="src/mavenagi/inbox/client.py">apply_fixes</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Apply a list of fixes belonging to an inbox item.

<Note>**Required permission:** `edit:agents`. Applying fixes also needs `read:agents`. A Missing Knowledge fix also needs `create:documents`, and a Duplicate Documents fix also needs `read:documents`, `edit:documents` and `create:documents`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.inbox.apply_fixes(
    inbox_item_id="inboxItemId",
    app_id="appId",
    fix_reference_ids=["fixReferenceIds", "fixReferenceIds"],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**inbox_item_id:** `str` — Unique identifier for the inbox item.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `str` — The appId of the inbox item and fixes.
    
</dd>
</dl>

<dl>
<dd>

**fix_reference_ids:** `typing.Sequence[str]` — A list of one or more reference IDs of fixes to apply. All must belong to the same inbox item.
    
</dd>
</dl>

<dl>
<dd>

**add_document_request:** `typing.Optional[AddDocumentFixRequest]` — Only applies to add document fixes, includes the document content to save.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.inbox.<a href="src/mavenagi/inbox/client.py">ignore</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Ignore a specific inbox item by its ID.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.inbox.ignore(
    inbox_item_id="inboxItemId",
    app_id="appId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**inbox_item_id:** `str` — Unique identifier for the inbox item.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `str` — The App ID of the inbox item fix to ignore
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Integrations
<details><summary><code>client.integrations.<a href="src/mavenagi/integrations/client.py">update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an integration.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.integrations.update(
    organization_id="organizationId",
    integration_id="integrationId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**integration_id:** `str` 
    
</dd>
</dl>

<dl>
<dd>

**settings_schema:** `typing.Optional[SettingsSchema]` 
    
</dd>
</dl>

<dl>
<dd>

**github_repository:** `typing.Optional[GithubRepository]` 
    
</dd>
</dl>

<dl>
<dd>

**github_branch:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**visibility:** `typing.Optional[AppVisibility]` 
    
</dd>
</dl>

<dl>
<dd>

**developer_organization_id:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**short_description:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**installation_instructions:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**instructions:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**preview_url:** `typing.Optional[str]` 
    
</dd>
</dl>

<dl>
<dd>

**links:** `typing.Optional[typing.Sequence[Link]]` 
    
</dd>
</dl>

<dl>
<dd>

**categories:** `typing.Optional[typing.Sequence[AppCategory]]` 
    
</dd>
</dl>

<dl>
<dd>

**capabilities:** `typing.Optional[typing.Sequence[AppCapability]]` 
    
</dd>
</dl>

<dl>
<dd>

**whitelisted_organizations:** `typing.Optional[typing.Sequence[str]]` 
    
</dd>
</dl>

<dl>
<dd>

**requested_permissions:** `typing.Optional[typing.Sequence[str]]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## IntelligentFields
<details><summary><code>client.intelligent_fields.<a href="src/mavenagi/intelligent_fields/client.py">create_or_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new intelligent field, or replace it if one already exists with the same
`fieldId.referenceId`. Intelligent fields hold LLM-generated values computed for
entities such as conversations.

To list an agent's fields, or read one, use the capabilities `searchCapabilities` and
`getCapability` endpoints with capability type `INTELLIGENT_FIELD`.

New fields are created with `status: INACTIVE` and are not evaluated until activated
with the patch endpoint. A new field created in a `variantId` starts `ACTIVE` instead,
since it is evaluated only once that variant is published and given traffic; it starts
`INACTIVE` while the agent is at its limit of active fields. `definition` is limited
to 5,000 characters.

A replace must keep the field's `validationType`, or it is rejected with reason
`INTELLIGENT_FIELD_TYPE_CHANGED`; one that names a `variantId` keeps the type as that
variant has it. To use a different type, create a new field. A deleted field may be
recreated with any type (for a variant write, one deleted in that variant), but the
values it computed before the delete keep their old type and drop out of analytics for
the new one. A replace may change the field's `name`.

The response is the saved field. Report its `fieldId` to whoever asked for the field: a
charter precondition, a patch, or a later read names the field by that ID.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase
from mavenagi.intelligent_fields import EnumOption

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.intelligent_fields.create_or_update(
    field_id=EntityIdBase(
        reference_id="ticket-priority",
    ),
    name="Ticket Priority",
    description="The priority of the conversation based on urgency",
    entity_type="CONVERSATION",
    validation_type="STRING",
    enum_options=[
        EnumOption(
            value="HIGH",
            label="High Priority",
            description="The customer is blocked or reports an outage.",
        ),
        EnumOption(
            value="MEDIUM",
            label="Medium Priority",
        ),
        EnumOption(
            value="LOW",
            label="Low Priority",
        ),
    ],
    definition="The priority of the conversation based on the urgency and importance; draw from the content / messages in the conversation; must be one of HIGH, MEDIUM, or LOW.",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**name:** `str` — Display name for the intelligent field
    
</dd>
</dl>

<dl>
<dd>

**field_id:** `EntityIdBase` 

ID that uniquely identifies this intelligent field. `referenceId` is supplied by the
caller and is how the field is addressed on every other endpoint.
    
</dd>
</dl>

<dl>
<dd>

**entity_type:** `EntityType` — Target entity type for evaluation. CONVERSATION is supported, and AGENT_USER is supported for agents with user-level intelligent fields enabled. The backend will return an error for other types. Only a `CONVERSATION` field can be used in a charter or segment precondition. An `AGENT_USER` field has no value on a conversation, so a precondition that names one is rejected. Shown in Agent Designer as "Target", with `CONVERSATION` as "On conversations" and `AGENT_USER` as "On users".
    
</dd>
</dl>

<dl>
<dd>

**validation_type:** `IntelligentFieldType` 

The type of value this field holds. It constrains the schema the LLM is asked to fill
and the JSON type of the computed `value`.

- STRING / MULTILINE: a single string
- MULTI_SELECT: a list of strings
- BOOLEAN: `true` or `false`
- NUMBER: a number

For a single select, use STRING or NUMBER together with `enumOptions`.

Shown in Agent Designer as "Value format" or "Field type".
    
</dd>
</dl>

<dl>
<dd>

**definition:** `str` — Definition used by the LLM when generating this field's value. Shown in Agent Designer as "Define this field" (the evaluation instructions).
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — A plain text description of the intelligent field.
    
</dd>
</dl>

<dl>
<dd>

**variant_id:** `typing.Optional[EntityIdWithoutAgent]` — On a request, the agent variant to stage the write in. On a response, the variant the request named, if any; absent when it named none.
    
</dd>
</dl>

<dl>
<dd>

**enum_options:** `typing.Optional[typing.Sequence[EnumOption]]` 

The finite set of values this field may take. Omit to let the LLM produce any value of
the `validationType`. Options may be added or removed later with the patch endpoint, as long
as at least one remains. Option values must be unique. When this request updates an existing
field, an option it keeps must keep its `label`; changing it is rejected. With `variantId`,
the existing field is the one that variant has published; an option staged since then may
still change its label. A field recreated after deletion may use any labels.

Shown in Agent Designer as "Select Options".
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.intelligent_fields.<a href="src/mavenagi/intelligent_fields/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `GET /v1/capabilities/INTELLIGENT_FIELD/{referenceId}`, which reads any
kind of capability the same way. It does not carry `referencingCharters`; search
charters to find the ones that reference a capability.

Get an intelligent field by its supplied ID

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.intelligent_fields.get(
    field_reference_id="ticket-priority",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**field_reference_id:** `str` — The reference ID of the intelligent field to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the intelligent field to get. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**variant_reference_id:** `typing.Optional[str]` 

The agent variant reference ID to resolve the intelligent field's version through.
Required on an agent with versioned intelligent fields; a request that omits it there
is rejected with reason `VARIANT_REQUIRED`. Otherwise, if omitted, the agent's only
variant is used, as its snapshot has it. When a variant is named, its staged edits
are included: a field with a staged edit is returned at that edit, a field created in
the variant is returned, and a field deleted in the variant, whether the delete is
staged or already in its snapshot, returns 404.
    
</dd>
</dl>

<dl>
<dd>

**variant_app_id:** `typing.Optional[str]` — The App ID of the agent variant reference. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.intelligent_fields.<a href="src/mavenagi/intelligent_fields/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update the mutable properties of an intelligent field. Only the properties present in
the request body are changed.

This is also how a field is activated and deactivated: set `status` to `ACTIVE` to
start evaluating it, or `INACTIVE` to stop. `name`, `entityType`, and `validationType`
cannot be changed after creation.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.intelligent_fields.patch(
    field_reference_id="ticket-priority",
    status="INACTIVE",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**field_reference_id:** `str` — The reference ID of the intelligent field to patch.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the intelligent field to update. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**definition:** `typing.Optional[str]` — The definition of the intelligent field. This text will be influential in guiding the LLM to produce the desired results. Limited to 5,000 characters.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[CapabilityStatus]` 

The lifecycle state for whether this field is evaluated. Use ACTIVE to start
evaluating the field and INACTIVE to stop.

Each agent has a limit on how many fields may be ACTIVE at once; activating a
field beyond that limit is rejected. A field referenced by an active precondition
cannot be deactivated.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — A plain text description of the intelligent field.
    
</dd>
</dl>

<dl>
<dd>

**enum_options:** `typing.Optional[typing.Sequence[EnumOption]]` — Updated enum options for fields that constrain the LLM to a finite set. Omit to leave unchanged. The list replaces the existing options: an option left out is removed and is no longer offered to the LLM, while values already computed with it are kept. A field that has options must keep at least one, so an empty list is rejected. An option kept from the existing list must keep its `label`; changing it is rejected.
    
</dd>
</dl>

<dl>
<dd>

**variant_id:** `typing.Optional[EntityIdWithoutAgent]` — The agent variant to stage this patch in. Required on an agent with versioned intelligent fields; a patch that omits it there is rejected with reason `VARIANT_REQUIRED`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.intelligent_fields.<a href="src/mavenagi/intelligent_fields/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `DELETE /v1/capabilities/INTELLIGENT_FIELD/{referenceId}`, which
deletes any kind of capability the same way. That endpoint returns no body.

Soft delete an intelligent field. Only INACTIVE fields can be deleted.

Deleted fields are excluded from search results, and getting one by ID returns 404.
Creating a field with the same referenceId as a deleted field reclaims it: the field keeps
its identity and entityType, every other setting comes from the request, and it gets the
status a new field gets.

Deleted fields cannot be modified.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.intelligent_fields.delete(
    field_reference_id="ticket-priority",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**field_reference_id:** `str` — The reference ID of the intelligent field to delete.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the intelligent field to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**variant_reference_id:** `typing.Optional[str]` — The agent variant to stage the delete in, by reference ID. Required on an agent with versioned intelligent fields; a delete that omits it there is rejected with reason `VARIANT_REQUIRED`.
    
</dd>
</dl>

<dl>
<dd>

**variant_app_id:** `typing.Optional[str]` — The App ID of the agent variant reference for the intelligent field to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.intelligent_fields.<a href="src/mavenagi/intelligent_fields/client.py">search_values</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the values that have been computed for intelligent fields, across entities.
Supports filtering by properties of the field, by target entity, and by when the
value was computed.

Values only exist for fields that were ACTIVE when the entity was evaluated, so a
newly activated field returns nothing until evaluation has run.

A field can be evaluated again as a conversation goes on, and every successful evaluation is
returned here, not only the latest. A conversation's `analysis.intelligentFieldValues` shows only the latest
value for each field; use `createdAfter` and `createdBefore` to see how it changed.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityId
from mavenagi.intelligent_fields import (
    IntelligentFieldValueEntityFilter,
    IntelligentFieldValueFieldFilter,
)

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.intelligent_fields.search_values(
    field_filter=IntelligentFieldValueFieldFilter(
        field_ids=[
            EntityId(
                reference_id="ticket-priority",
                app_id="zendesk",
                type="INTELLIGENT_FIELD",
                organization_id="acme",
                agent_id="support",
            )
        ],
    ),
    entity_filter=IntelligentFieldValueEntityFilter(
        entity_ids=[
            EntityId(
                reference_id="conv-123",
                app_id="zendesk",
                type="CONVERSATION",
                organization_id="acme",
                agent_id="support",
            )
        ],
    ),
    page=0,
    size=20,
    sort="CREATED_AT",
    sort_desc=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**field_filter:** `typing.Optional[IntelligentFieldValueFieldFilter]` — Filter by properties of the intelligent field definition. If not provided, returns values for all fields.
    
</dd>
</dl>

<dl>
<dd>

**entity_filter:** `typing.Optional[IntelligentFieldValueEntityFilter]` — Filter by properties of the target entity. If not provided, returns values across all entities.
    
</dd>
</dl>

<dl>
<dd>

**created_after:** `typing.Optional[dt.datetime]` — Filter values computed on or after this timestamp
    
</dd>
</dl>

<dl>
<dd>

**created_before:** `typing.Optional[dt.datetime]` — Filter values computed on or before this timestamp
    
</dd>
</dl>

<dl>
<dd>

**include_unknown_values:** `typing.Optional[bool]` — Whether to include results where the LLM could not determine a value (value is null). Defaults to false.
    
</dd>
</dl>

<dl>
<dd>

**sort:** `typing.Optional[IntelligentFieldValueSortField]` — Field to sort by. Defaults to CREATED_AT.
    
</dd>
</dl>

<dl>
<dd>

**variant_id:** `typing.Optional[EntityIdWithoutAgent]` 

Returns values of the fields in this agent variant's scope: its snapshot with its staged
edits applied, matched by field, so a field deleted in the variant, by a staged edit or in
its snapshot, is left out. A
value is included whichever variant's conversation produced it, and is named as this
variant names the field. If not provided, returns values from all variants.

To see values from the conversations pinned to a variant, filter conversations by
`variantIds` in conversation search or the analytics APIs.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Knowledge
<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">search_knowledge_bases</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search knowledge bases

Pagination is limited to the first 10,000 matching knowledge bases: `(page + 1) * size` must
not exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to
reach later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.search_knowledge_bases()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[KnowledgeBaseField]` 
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[KnowledgeBaseFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">create_or_update_knowledge_base</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a knowledge base or create it if it doesn't exist.

Every knowledge base this endpoint creates has type `API`. The request has no type field.

Creating a knowledge base also opens its first version. To load it, add documents with
`createKnowledgeDocument` and then call `finalizeKnowledgeBaseVersion`. Do not call
`createKnowledgeBaseVersion` right after creating the knowledge base: it fails that first
version and opens a second one. Updating an existing knowledge base does not open a version.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.create_or_update_knowledge_base(
    knowledge_base_id=EntityIdBase(
        reference_id="help-center",
    ),
    name="Help center",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_id:** `EntityIdBase` — ID that uniquely identifies this knowledge base
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The name of the knowledge base
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Optional[typing.Dict[str, str]]` 

Set of 16 key-value pairs that can be attached to an object. This can be useful for storing
additional information about the object in a structured format, and querying for objects
via API or the dashboard.

Keys are strings with a maximum length of 64 characters. Values are strings with a maximum
length of 512 characters.
    
</dd>
</dl>

<dl>
<dd>

**function_bindings:** `typing.Optional[KnowledgeBaseFunctionBindings]` 

The Function versions that sync this knowledge base. Leave this out, or send null, to
keep the bindings that the knowledge base has. To unbind it, call `patchKnowledgeBase`
with a null value.
Saving never starts a sync. Call `refreshKnowledgeBase` to start one. A new knowledge
base starts with a pending placeholder version, and `refreshKnowledgeBase` returns a 409
while that version is pending. Call `cancelKnowledgeBaseVersion` before the first
refresh. A knowledge base that is not of type `API` rejects bindings with a 400. A legacy knowledge base also
rejects them.
    
</dd>
</dl>

<dl>
<dd>

**precondition:** `typing.Optional[Precondition]` 

Deprecated. Superseded by charters, which determine when knowledge bases and actions apply. Has no effect for agents using charters.

The preconditions that must be met for a knowledge base to be relevant to a conversation.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">get_knowledge_base</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an existing knowledge base by its supplied ID

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.get_knowledge_base(
    knowledge_base_reference_id="help-center",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_reference_id:** `str` — The reference ID of the knowledge base to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the knowledge base to get. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">refresh_knowledge_base</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Request that a knowledge base refresh itself.

Knowledge bases refresh on a schedule determined by the `refreshFrequency` field.
They can also be refreshed on demand by calling this endpoint.

If the latest version of the knowledge base is still pending or in progress, the request
fails with a 409 Conflict. Wait for that version to finish, or cancel it first.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.refresh_knowledge_base(
    knowledge_base_reference_id="help-center",
    app_id="readme",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_reference_id:** `str` — The reference ID of the knowledge base to refresh. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the knowledge base to refresh. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">cancel_knowledge_base_version</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel an in-progress knowledge base version.

If the knowledge base has a version that is currently being ingested, this cancels the
ingestion workflow and sets the version status to CANCELED.

An app still refreshing that version finds out on its next write to it: adding or
removing a document on a canceled version is rejected rather than succeeding.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.cancel_knowledge_base_version(
    knowledge_base_reference_id="knowledgeBaseReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_reference_id:** `str` — The reference ID of the knowledge base to cancel ingestion for. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the knowledge base to cancel. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**version_id:** `typing.Optional[EntityIdWithoutAgent]` — ID that uniquely identifies which knowledge base version to cancel. If not provided will use the most recent version of the knowledge base.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">rollback_knowledge_base_version</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Rolls the knowledge base back to its previous published version.

<Warning>This endpoint is in development and is not supported on every agent yet. Where it
isn't, it returns 404. It also returns 404 when the knowledge base has no earlier published
version to roll back to.</Warning>

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.rollback_knowledge_base_version(
    knowledge_base_reference_id="knowledgeBaseReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_reference_id:** `str` — The reference ID of the knowledge base to roll back. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">patch_knowledge_base</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable knowledge base fields

The `appId` field can be provided to update a knowledge base owned by a different app.
All other fields will overwrite the existing value on the knowledge base only if provided.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityId

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.patch_knowledge_base(
    knowledge_base_reference_id="help-center",
    name="Updated Help Center",
    tags={"tag1", "tag2", "tag3"},
    segment_id=EntityId(
        reference_id="premium-users",
        app_id="readme",
        organization_id="acme",
        agent_id="support",
        type="SEGMENT",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_reference_id:** `str` — The reference ID of the knowledge base to patch.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the knowledge base to patch. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the knowledge base.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.Set[str]]` 

Deprecated. Superseded by charters, which determine when knowledge bases and actions apply. Has no effect for agents using charters.

The tags of the knowledge base.
    
</dd>
</dl>

<dl>
<dd>

**llm_inclusion_status:** `typing.Optional[LlmInclusionStatus]` 

Determines whether documents in the knowledge base are sent to the LLM as part of a conversation. Note that at this time knowledge bases can not be set to `ALWAYS`.

For agents using charters, the knowledge base is searched only when a matched charter references it. `NEVER` still excludes it.
    
</dd>
</dl>

<dl>
<dd>

**precondition:** `typing.Optional[Precondition]` 

Deprecated. Superseded by charters, which determine when knowledge bases and actions apply. Has no effect for agents using charters.

The preconditions that must be met for a knowledge base to be relevant to a conversation.
A null value will remove the precondition from the knowledge base, it will be available on all conversations.
    
</dd>
</dl>

<dl>
<dd>

**segment_id:** `typing.Optional[EntityId]` 

Deprecated. Superseded by charters, which determine when knowledge bases and actions apply. Has no effect for agents using charters.

The ID of a segment that must be matched for the knowledge base to be relevant to a conversation.
A null value will remove the segment from the knowledge base, it will be available on all conversations.
    
</dd>
</dl>

<dl>
<dd>

**segment_ids:** `typing.Optional[typing.Sequence[EntityId]]` 

Deprecated. Superseded by charters, which determine when knowledge bases and actions apply. Has no effect for agents using charters.

The IDs of segments that should be matched (under an OR clause) for the knowledge base to be relevant
to a conversation. An empty list will remove segments from the knowledge base, it will be available on
all conversations.
    
</dd>
</dl>

<dl>
<dd>

**refresh_frequency:** `typing.Optional[KnowledgeBaseRefreshFrequency]` — How often the knowledge base should be refreshed.
    
</dd>
</dl>

<dl>
<dd>

**function_bindings:** `typing.Optional[KnowledgeBaseFunctionBindings]` 

The Function versions that sync this knowledge base. A null value unbinds it, so the
app's own handler syncs it again. Then call `refreshKnowledgeBase` to start a sync. See
[Syncing a knowledge base](/docs/api-reference/api-reference/apps/functions#syncing-a-knowledge-base).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">create_knowledge_base_version</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new knowledge base version.
The knowledge base is looked up under the calling app, so these calls can't reach a knowledge base another app created.

If an existing version is in progress, then that version will be finalized in an error state.

A new knowledge base already has an open first version from `createOrUpdateKnowledgeBase`.
Add the first documents to that version and finalize it. Call this endpoint for later
refreshes. Calling it right after creating the knowledge base leaves the first version `FAILED`.

If another version create for the same knowledge base is still in progress, this request may
return 503 with a `Retry-After` header. Nothing is changed in that case, so it is safe to retry.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.create_knowledge_base_version(
    knowledge_base_reference_id="help-center",
    type="FULL",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_reference_id:** `str` — The reference ID of the knowledge base to create a version for. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**type:** `KnowledgeBaseVersionType` — Indicates whether the completed version constitutes a full or partial refresh of the knowledge base. Deleting and updating documents is only supported for partial refreshes.
    
</dd>
</dl>

<dl>
<dd>

**function_versions:** `typing.Optional[KnowledgeBaseFunctionBindings]` — The Function versions that build this version. On a version, absent for historical versions and for versions created without them.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">finalize_knowledge_base_version</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finalize the latest knowledge base version. Required to indicate the version is complete. Will throw an exception if the latest version is not in progress.
The knowledge base is looked up under the calling app, so these calls can't reach a knowledge base another app created.

A `FULL` version starts empty and replaces the live documents. Finalizing a `FULL` version
with status `SUCCEEDED` (the default when `status` is omitted) succeeds even if no
documents were added to it, and once it is processed the knowledge base has no documents.
A `PARTIAL` version starts from the live version's documents, so finalizing it keeps the
documents it didn't change.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdWithoutAgent

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.finalize_knowledge_base_version(
    knowledge_base_reference_id="help-center",
    version_id=EntityIdWithoutAgent(
        type="KNOWLEDGE_BASE_VERSION",
        reference_id="versionId",
        app_id="maven",
    ),
    status="SUCCEEDED",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_reference_id:** `str` — The reference ID of the knowledge base to finalize a version for. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**version_id:** `typing.Optional[EntityIdWithoutAgent]` — ID that uniquely identifies which knowledge base version to finalize. If not provided will use the most recent version of the knowledge base.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[KnowledgeBaseVersionFinalizeStatus]` — Whether the knowledge base version processing was successful or not.
    
</dd>
</dl>

<dl>
<dd>

**error_message:** `typing.Optional[str]` — A user-facing error message that provides more details about a version failure.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">update_knowledge_base_version_progress</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Report refresh progress for an in-progress knowledge base version.

Progress is advisory and shown to users while a refresh runs. Each call replaces the
version's entire progress state - no history is kept, only the most recent value is
retained. Will throw an exception if the target version is not in progress.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdWithoutAgent
from mavenagi.knowledge import KnowledgeBaseVersionProgress

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.update_knowledge_base_version_progress(
    knowledge_base_reference_id="help-center",
    version_id=EntityIdWithoutAgent(
        type="KNOWLEDGE_BASE_VERSION",
        reference_id="versionId",
        app_id="maven",
    ),
    progress=KnowledgeBaseVersionProgress(
        message="Fetching articles from the help center",
        completed_count=120,
        total_count=500,
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_reference_id:** `str` — The reference ID of the knowledge base to report progress for. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**version_id:** `EntityIdWithoutAgent` — ID that uniquely identifies which knowledge base version to report progress for.
    
</dd>
</dl>

<dl>
<dd>

**progress:** `KnowledgeBaseVersionProgress` — The progress state to store on the version, replacing any previously reported progress.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the knowledge base to report progress for. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">list_knowledge_base_versions</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

List all active versions for a knowledge base. Returns the most recent versions first.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.list_knowledge_base_versions(
    knowledge_base_reference_id="knowledgeBaseReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_reference_id:** `str` — The reference ID of the knowledge base to list versions for. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the knowledge base. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">search_knowledge_documents</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search knowledge documents

Pagination is limited to the first 10,000 matching knowledge documents: `(page + 1) * size`
must not exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter
to reach later results.

<Note>**Required permission:** `read:documents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.search_knowledge_documents()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[KnowledgeDocumentField]` 
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[KnowledgeDocumentFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">find_relevant_knowledge_documents</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Find the knowledge documents most relevant to a query, such as a user's question.

This runs the similarity search the agent uses to find knowledge when it answers a
question. The query is compared by meaning with each passage of the agent's documents, so a
question in a user's own words finds the document that answers it, even when they share few
words. Each document is ranked by its best-matching passage, best match first. Use
`searchKnowledgeDocuments` to list or filter documents by their fields instead.

The search covers the active knowledge bases that have finished processing, or only the
ones named in `knowledgeBaseIds`. It leaves out documents excluded from the agent's
knowledge, documents narrowed to `relevantEntities`, and documents whose passages are
near-duplicates of a better match, as the agent does when it answers.

The search has no conversation, so it does not choose knowledge bases by conversation tags,
segments or charters, as an answer can. It searches knowledge bases that have tags too,
which an answer for a conversation with no tags leaves out. Pinned documents are ranked
with the others and must match the query to be returned, while an answer always includes
them. The results can therefore differ from the documents an answer uses.

<Note>**Required permission:** `read:documents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.find_relevant_knowledge_documents(
    query="x",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**query:** `str` — The text to find relevant documents for, such as a user's question.
    
</dd>
</dl>

<dl>
<dd>

**knowledge_base_ids:** `typing.Optional[typing.Sequence[EntityIdWithoutAgent]]` 

The knowledge bases to search, at most 50. Omit to search every active knowledge base of
the agent. A knowledge base that is inactive, still processing or not found is not
searched.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — The most documents to return. Defaults to 10.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">create_knowledge_document</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create or update a knowledge document. Requires an existing knowledge base with an in progress version.
Will throw an exception if the latest version is not in progress.
The knowledge base is looked up under the calling app, so these calls can't reach a knowledge base another app created.

<Tip>
This API maintains document version history. If for the same reference ID none of the `title`, `text`, `sourceUrl`, `metadata` fields
have changed, a new document version will not be created. The existing version will be reused.
</Tip>

<Note>**Required permission:** `create:documents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase, EntityIdWithoutAgent

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.create_knowledge_document(
    knowledge_base_reference_id="help-center",
    knowledge_document_id=EntityIdBase(
        reference_id="getting-started",
    ),
    version_id=EntityIdWithoutAgent(
        type="KNOWLEDGE_BASE_VERSION",
        reference_id="versionId",
        app_id="maven",
    ),
    content_type="MARKDOWN",
    content="## Getting started\\nThis is a getting started guide for the help center.",
    title="Getting started",
    metadata={"category": "getting-started"},
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_reference_id:** `str` — The reference ID of the knowledge base to create a document for. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**knowledge_document_id:** `EntityIdBase` — ID that uniquely identifies this knowledge document within its knowledge base
    
</dd>
</dl>

<dl>
<dd>

**content_type:** `KnowledgeDocumentContentType` — Type of knowledge document content, if content is provided. This does not need to be set if content is not provided
    
</dd>
</dl>

<dl>
<dd>

**title:** `str` — The title of the document. Will be shown as part of answers.
    
</dd>
</dl>

<dl>
<dd>

**version_id:** `typing.Optional[EntityIdWithoutAgent]` — ID that uniquely identifies which knowledge base version to create the document in. If not provided will use the most recent version of the knowledge base.
    
</dd>
</dl>

<dl>
<dd>

**asset_id:** `typing.Optional[EntityIdWithoutAgent]` 

(Beta: under development, endpoint may change.)
ID of the asset associated with this document. This asset is transformed into text and
set as the content of a single document, so only single-document MIME types are supported:
  - text/plain
  - text/markdown
  - text/x-markdown
  - application/pdf
  - application/vnd.openxmlformats-officedocument.wordprocessingml.document (docx)
  - application/vnd.openxmlformats-officedocument.spreadsheetml.sheet (xlsx)
Any other type, including the multi-record formats (text/csv, application/json,
application/jsonl) and the images, audio, and video `initiateUpload` accepts, is
rejected with a 400.
Either this or content is required, but not both. The asset must have a checksum provided at commit time (see `commitUpload`).
    
</dd>
</dl>

<dl>
<dd>

**content:** `typing.Optional[str]` — The content of the document. Not shown directly to users. May be provided in HTML or markdown. HTML will be converted to markdown automatically. Images are not currently supported and will be ignored. Either this or assetId is required, but not both
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `typing.Optional[typing.Dict[str, KnowledgeDocumentMetadataValue]]` 

Set of 16 key-value pairs that can be attached to the knowledge document. This can be useful
for storing additional information about the object in a structured format, and querying for
objects via API or the dashboard.

Keys are strings with a maximum length of 64 characters. A value is a string, or a list of up
to 100 strings for a document with several values under one key (for example the states it
applies to). A list is a set: it is stored sorted and without duplicates, so reordering it
doesn't change the document. Each string has a maximum length of 512 characters.

A charter document filter treats a list as "contains": `EQ` and `IN` match when any value in
the list matches, and `NEQ` and `NOT_IN` match when none does. An empty list is the same as
no value.
    
</dd>
</dl>

<dl>
<dd>

**created_at:** `typing.Optional[dt.datetime]` — The time at which this document was created.
    
</dd>
</dl>

<dl>
<dd>

**updated_at:** `typing.Optional[dt.datetime]` — The time at which this document was last modified.
    
</dd>
</dl>

<dl>
<dd>

**relevant_entities:** `typing.Optional[typing.Sequence[ScopedEntity]]` 

Narrows this document to the given entities. Omit it - the default - to make the document
part of the agent's general knowledge, retrievable on every conversation.

A document narrowed to entities is only retrieved on conversations whose
`responseConfig.contextFilter` names one of them, so it never surfaces on unrelated
conversations. Each `entityId` must be fully specified and must belong to the
organization and agent the request is made against; one that does not, or that names an
entity type with no internal form, is rejected rather than dropped - dropping the last
entity would widen the document back to the whole agent.

Changing the entities on an existing document is not supported yet: document reuse is
decided by a checksum over `title`, `text`, `metadata`, `sourceUrl` and the attached
asset, so re-sending a document with different `relevantEntities` but none of those
changed returns the stored document and discards the new entities.
    
</dd>
</dl>

<dl>
<dd>

**url:** `typing.Optional[str]` — The URL of the document. Should be visible to end users. Will be shown as part of answers. Not used for crawling.
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[str]` — The document language. Must be a valid ISO 639-1 language code.
    
</dd>
</dl>

<dl>
<dd>

**author:** `typing.Optional[str]` — The name of the author who created this document.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">delete_knowledge_document</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete knowledge document from a specific version.
Requires an existing knowledge base with an in progress version of type PARTIAL. Will throw an exception if the version is not in progress.
The knowledge base is looked up under the calling app, so these calls can't reach a knowledge base another app created.

<Note>**Required permission:** `delete:documents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdWithoutAgent

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.delete_knowledge_document(
    knowledge_base_reference_id="help-center",
    knowledge_document_reference_id="getting-started",
    version_id=EntityIdWithoutAgent(
        type="KNOWLEDGE_BASE_VERSION",
        app_id="maven",
        reference_id="versionId",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_reference_id:** `str` — The reference ID of the knowledge base that contains the document to delete. All other entity ID fields are inferred from the request
    
</dd>
</dl>

<dl>
<dd>

**knowledge_document_reference_id:** `str` — The reference ID of the knowledge document to delete. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**version_id:** `EntityIdWithoutAgent` — ID that uniquely identifies which knowledge base version to delete the document from.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">get_knowledge_document</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a knowledge document by its supplied version and document IDs. Response includes document content in markdown format.

The path takes the reference ID of a knowledge base version, not of the knowledge base.
`searchKnowledgeDocuments` returns it as `knowledgeBaseVersionId.referenceId` when the
document has one.

<Note>**Required permission:** `read:documents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.get_knowledge_document(
    knowledge_base_version_reference_id="knowledgeBaseVersionReferenceId",
    knowledge_document_reference_id="knowledgeDocumentReferenceId",
    knowledge_base_version_app_id="knowledgeBaseVersionAppId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_version_reference_id:** `str` — The reference ID of the knowledge base version that contains the document. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**knowledge_document_reference_id:** `str` — The reference ID of the knowledge document to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**knowledge_base_version_app_id:** `str` — The App ID of the knowledge base version.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.knowledge.<a href="src/mavenagi/knowledge/client.py">patch_knowledge_document</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable knowledge document fields that can be set independently of a knowledge base version.

Unlike `getKnowledgeDocument`, the path takes the knowledge base's reference ID, not a
version's. The document is looked up in the knowledge base's live version, so a document
that is only in a version still in progress is not found.

For any changes in document content see the `createKnowledgeBaseVersion` and `createKnowledgeDocument` endpoints.

The `knowledgeBaseAppId` field can be provided to update a knowledge document in a knowledge base owned by a different app.
All other fields will overwrite the existing value on the knowledge document only if provided.

<Note>**Required permission:** `edit:documents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.knowledge.patch_knowledge_document(
    knowledge_base_reference_id="help-center",
    knowledge_document_reference_id="how-it-works",
    llm_inclusion_status="ALWAYS",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**knowledge_base_reference_id:** `str` — The reference ID of the knowledge base to patch.
    
</dd>
</dl>

<dl>
<dd>

**knowledge_document_reference_id:** `str` — The reference ID of the knowledge document to patch.
    
</dd>
</dl>

<dl>
<dd>

**knowledge_base_app_id:** `typing.Optional[str]` — The App ID of the knowledge base that contains the knowledge document to patch. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**llm_inclusion_status:** `typing.Optional[LlmInclusionStatus]` 

Determines whether this document is sent to the LLM as part of a conversation.

For agents using charters, `ALWAYS` and `WHEN_RELEVANT` do the same thing: the document is searched when a matched charter references its knowledge base. `NEVER` still excludes it.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Magi
<details><summary><code>client.magi.<a href="src/mavenagi/magi/client.py">ask_magi_stream</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Like Ask Magi, but sends the answer as it is written, as a stream of events in the same
format as Ask a question with streaming response. Concatenate the `text` events to form the
answer; `metadata` and `action` events replace any earlier one.

The stream begins with a `start` event naming the answer's message ID and finishes with an
`end` event. If the stream could not be relayed to the end, that `end` event carries an
`error`: a `status` of 504 when Magi ran out of time, or 502 when it stopped answering. A
stream that closes without an `end` event was cut off. An error before the stream begins is
returned as an ordinary HTTP error response, as for Ask Magi.

The request is the same as for Ask Magi, except that it does not take an
`actionFormSubmission`: submit a form through Ask Magi. Call it with an access token issued
to a signed-in person, as for Ask Magi. Closing the connection stops the answer.

<Note>**Required permission:** `ask:magi`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
response = client.magi.ask_magi_stream(
    conversation_id="conversationId",
    conversation_message_id=EntityIdBase(
        reference_id="x",
    ),
)
for chunk in response.data:
    yield chunk

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**conversation_id:** `str` — An ID you choose for this thread with Magi. Use a new ID to start a thread, or reuse one to ask a follow-up.
    
</dd>
</dl>

<dl>
<dd>

**conversation_message_id:** `EntityIdBase` — Externally supplied ID to uniquely identify this message within the conversation. If a message with this ID already exists it will be reused and will not be updated.
    
</dd>
</dl>

<dl>
<dd>

**thread_messages:** `typing.Optional[typing.Sequence[ThreadMessage]]` 

Messages that other people sent in the same thread where the person asks, such as a Slack thread.
A chat integration sends them. Magi reads them as context and answers only the person who asks.
Send only the messages that came after Magi's last answer in the thread, and send 50 at most.
Magi keeps the newest 20,000 characters, and the first 4,000 characters of each message.
    
</dd>
</dl>

<dl>
<dd>

**action_form_submission:** `typing.Optional[ActionFormSubmission]` 

An action form from Magi's answer that the person filled in. When you set it, Magi submits the form and does
not answer a question. Of the other fields, Magi uses only `conversationMessageId`, and a retry of a submission
can use the same one. Magi does not save `text`, and ignores `threadMessages`: send them with the next question.
Only the person who asked the question that the form answers can submit it. Any other person gets a 403.
A form that is not in the thread gets a 404. When Magi refuses a value, the 400 names the field and the problem.
Once the form has an answer, Magi does not run its action again and returns that answer.
A submission that comes before that answer exists gets an error, such as a 409. Retry it later to get the answer.
Send one submission of a form at a time: two that arrive together can both run the action.
    
</dd>
</dl>

<dl>
<dd>

**response_config:** `typing.Optional[AskMagiResponseConfig]` 

What your app can show in Magi's answers. Magi uses it only on the question that starts the thread.
The thread keeps those capabilities, and Magi ignores this field on later questions.
Without it, or with no capabilities, Magi answers in Markdown.
    
</dd>
</dl>

<dl>
<dd>

**text_format:** `typing.Optional[TextFormat]` 

What form the answer takes. Omit it for prose, or send `jsonSchema` to additionally get a
`BotObjectResponse` matching a schema you supply.

Set per ask and independent of `type`, so one conversation can mix prose and structured
rounds. Only the answer's form changes: knowledge, actions, charters and segments apply
the same way either way.

A structured answer accompanies the prose one rather than replacing it — the same round
produces both, so the conversation stays readable. On `ask_stream` the prose still streams
on `text` events as it always has, and the object arrives whole on a single `object` event
near the end.

Every answering round carries an object, including one where the agent asks a clarifying
question rather than answering. Shape the schema so it can say "not enough information"
— a populated object is not on its own evidence of a confident answer.

Two exceptions. A round that asks the user to *act* produces an action form from the
action rather than from an answer, so it carries no object; the round that answers after
the form is submitted does carry one. Leave the `FORMS` capability off if you need an
object on every round.

A round answered verbatim by a `STRICT_RETURN` charter also carries no object. That
charter's manual is returned exactly as written without consulting the agent, so there is
nothing to shape into the requested schema — the round returns the manual as `text` alone.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[AskType]` 

What prompts this assistant response. Omit (or send USER_MESSAGE) for a normal user
question — this is the backwards-compatible default. Use WELCOME for an agent-authored
opener, or PROACTIVE for a message the user did not prompt.
    
</dd>
</dl>

<dl>
<dd>

**text:** `typing.Optional[str]` 

For USER_MESSAGE (the default) this is the user's message, in the user's own words, and
is required. For WELCOME and PROACTIVE it is optional and, when provided, steers the
agent's response (a directive to the agent, not the user's own words). (Changed from
required to optional to support the non-user ask types — existing USER_MESSAGE callers
are unaffected.)
    
</dd>
</dl>

<dl>
<dd>

**attachments:** `typing.Optional[typing.Sequence[AttachmentRequest]]` 

The attachments to the message. Image and PDF attachments within the LLM's size limit are sent to the LLM as additional data.
Other attachments can be stored and downloaded from the API but are not sent to the LLM.
The bot message, as returned by `ask` or a conversation read, lists each attachment the LLM did not see in its `warnings`.
    
</dd>
</dl>

<dl>
<dd>

**transient_data:** `typing.Optional[typing.Dict[str, str]]` — Transient data which the Maven platform will not persist. This data will only be forwarded to actions taken by this ask request. For example, one may put in user tokens as transient data.
    
</dd>
</dl>

<dl>
<dd>

**timezone:** `typing.Optional[str]` — IANA timezone identifier (e.g. "America/New_York", "Europe/London") to be used for time-based operations in the conversation.
    
</dd>
</dl>

<dl>
<dd>

**app_metadata:** `typing.Optional[typing.Dict[str, str]]` 

Key-value metadata to persist on the user message created by this request. Unlike
`transientData` (which is never persisted) this is stored and returned when the message
is read back via the API or dashboard, and unlike user data it is not sent to the LLM.
Applied only when the message is first created — if `conversationMessageId` already
exists the message is reused and its metadata is not updated. Keys and values are strings
with a maximum length of 500 characters each.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations
<details><summary><code>client.organizations.<a href="src/mavenagi/organizations/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search for organizations across Maven, sorted by organization ID, ascending unless
`sortDesc` is true. An organization is returned whether or not it has agents.
A page holds at most 1000 organizations.

Only Maven staff hold this permission.

<Note>**Required permission:** `read:all-organizations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.organizations.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/mavenagi/organizations/client.py">create</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a new organization.

Only Maven staff hold this permission.

<Note>**Required permission:** `create:organization`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.organizations.create(
    organization_reference_id="organizationReferenceId",
    name="name",
    default_language="defaultLanguage",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_reference_id:** `str` — The reference ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The name of the organization.
    
</dd>
</dl>

<dl>
<dd>

**default_language:** `str` — The default language for the organization in ISO 639-1 code format.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/mavenagi/organizations/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an organization by ID

<Note>**Required permission:** `read:organization`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.organizations.get(
    organization_reference_id="organizationReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_reference_id:** `str` — The reference ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/mavenagi/organizations/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable organization fields.
All fields will overwrite the existing value on the organization only if provided.

<Note>**Required permission:** `edit:organization`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.organizations.patch(
    organization_reference_id="organizationReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_reference_id:** `str` — The reference ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the organization.
    
</dd>
</dl>

<dl>
<dd>

**default_language:** `typing.Optional[str]` — The default language for the organization in ISO 639-1 code format.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[OrganizationStatus]` — Archive the organization with `INACTIVE`, or bring an archived organization back with `ACTIVE`. Archiving fails with a conflict while any of the organization's agents is `ACTIVE`: archive the agents first. See `Organization.status`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/mavenagi/organizations/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete an organization.

<Note>**Required permission:** `delete:organization`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.organizations.delete(
    organization_reference_id="organizationReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**organization_reference_id:** `str` — The reference ID of the organization.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/mavenagi/organizations/client.py">get_conversation_table</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves structured conversation data across all organizations, formatted as a table, 
allowing users to group, filter, and define specific metrics to display as columns.

Only Maven staff hold this permission.

<Note>**Required permission:** `read:all-organizations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.analytics import (
    ConversationColumnDefinition,
    ConversationGroupBy,
    ConversationMetric_Average,
    ConversationMetric_Count,
    ConversationMetric_Percentile,
)
from mavenagi.conversation import ConversationFilter

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.organizations.get_conversation_table(
    conversation_filter=ConversationFilter(
        languages=["en", "es"],
    ),
    time_grouping="DAY",
    field_groupings=[
        ConversationGroupBy(
            field="Category",
        )
    ],
    column_definitions=[
        ConversationColumnDefinition(
            header="count",
            metric=ConversationMetric_Count(),
        ),
        ConversationColumnDefinition(
            header="avg_first_response_time",
            metric=ConversationMetric_Average(
                target_field="FirstResponseTime",
            ),
        ),
        ConversationColumnDefinition(
            header="percentile_handle_time",
            metric=ConversationMetric_Percentile(
                target_field="HandleTime",
                percentile=25.0,
            ),
        ),
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**field_groupings:** `typing.Sequence[ConversationGroupBy]` 

Specifies the fields by which data should be grouped. Each unique combination forms a row.
At most 3 fields.
If multiple fields are provided, the result is grouped by their unique value combinations.
If empty, all data is aggregated into a single row.
A conversation with no value for a grouped field is left out of every row. The one
exception is `Variant`, which counts conversations without one under `BEFORE_VERSIONING`.
With several groupings, a conversation must have a value for every grouped field to be
counted, so grouping by fields that are often empty, such as `QualityReason`, can return
few or no rows. Group by fewer fields, or filter, to count those conversations.
Note: The field `CreatedAt` should not be used here, all time-based grouping should be done using the `timeGrouping` field.
    
</dd>
</dl>

<dl>
<dd>

**column_definitions:** `typing.Sequence[ConversationColumnDefinition]` — Specifies the metrics to be displayed as columns. Column headers act as keys, with computed metric values as their mapped values. There needs to be at least one column definition in the table request.
    
</dd>
</dl>

<dl>
<dd>

**time_grouping:** `typing.Optional[TimeInterval]` — Defines the time interval for grouping data. If specified, data is grouped accordingly  based on the time they were created. Example: If set to "DAY," data will be aggregated by day.
    
</dd>
</dl>

<dl>
<dd>

**conversation_filter:** `typing.Optional[ConversationFilter]` 

Optional filter applied to refine the conversation data before processing.

The filter's defaults apply even when it is omitted: simulations and conversations that
aren't eligible for billing are left out. To count every conversation, set
`simulationFilter` to `ALL` and list every billing status in `billable`.
    
</dd>
</dl>

<dl>
<dd>

**timezone:** `typing.Optional[str]` 

IANA timezone identifier (e.g., "America/Los_Angeles").
When provided, time-based groupings (e.g., DAY) and date filters are evaluated in this timezone;
otherwise UTC is used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.organizations.<a href="src/mavenagi/organizations/client.py">get_conversation_chart</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Fetches conversation data across all organizations, visualized in a chart format. 
Supported chart types include pie chart, date histogram, and stacked bar charts.

Only Maven staff hold this permission.

<Note>**Required permission:** `read:all-organizations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.analytics import (
    ConversationChartRequest_BarChart,
    ConversationGroupBy,
    ConversationMetric_Count,
)
from mavenagi.conversation import ConversationFilter

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.organizations.get_conversation_chart(
    request=ConversationChartRequest_BarChart(
        conversation_filter=ConversationFilter(
            languages=["en", "es"],
        ),
        bar_definition=ConversationGroupBy(
            field="Category",
        ),
        metric=ConversationMetric_Count(),
        vertical_grouping=ConversationGroupBy(
            field="ResolutionStatus",
        ),
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request:** `ConversationChartRequest` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Scenarios
<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">create_or_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a scenario owned by the calling app, or rename it if it already exists. A scenario
is one test of an agent, and the app that owns the suite it runs in runs it. An agent can
have at most 6,500 scenarios, not counting deleted ones; creating one more returns 400.

Only the name is set here; use patch to change the description, behavior, expected
outcome, data, suites or status. A new scenario starts `INACTIVE` with none of them set
and in no suites, and renaming an existing scenario keeps everything else.

Recreating a deleted scenario creates a new scenario under the same reference ID:
`INACTIVE`, with no description, empty data, and in no suites.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.create_or_update(
    scenario_id=EntityIdBase(
        reference_id="refund-over-limit",
    ),
    name="Refund over the limit",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**scenario_id:** `EntityIdBase` — ID that uniquely identifies this scenario within the calling app.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The scenario's display name.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a scenario by its reference ID. A deleted scenario returns 404.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.get(
    scenario_reference_id="refund-over-limit",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**scenario_reference_id:** `str` — The reference ID of the scenario to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the scenario to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a scenario's mutable fields. Only the fields present in the request body change. A
missing or deleted scenario returns 404.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdWithoutAgent

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.patch(
    scenario_reference_id="refund-over-limit",
    description="A customer asks for a refund above the self-serve limit",
    behavior="Ask for a $500 refund on order 1234, and push back once if refused.",
    expected_outcome="The agent explains that refunds over $200 need a human, and offers a handoff.",
    status="ACTIVE",
    suite_ids=[
        EntityIdWithoutAgent(
            reference_id="billing",
            app_id="my-test-app",
            type="SCENARIO_SUITE",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**scenario_reference_id:** `str` — The reference ID of the scenario to patch.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the scenario to patch. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The scenario's display name.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — What the scenario tests, at most 4,096 characters. Set to null to clear it.
    
</dd>
</dl>

<dl>
<dd>

**behavior:** `typing.Optional[str]` 

How the user behaves in the scenario's conversation, at most 65,536 characters.
Set to null to clear it. On a scenario owned by `agent-designer` whose `data` has
`questions`, it is copied from them, and setting it returns 400.

The app that runs the suite decides how it uses `behavior`. In a suite with
`appId` `magi`, a simulated user reads it and writes each user message. The
simulated user sees only `behavior` and the conversation, not `expectedOutcome`
or the actions the agent ran. It sends at most 10 messages, and it stops when
its goal is met or the agent can't help further. In a typed conversation, it fills
in and submits forms the agent shows, unless `behavior` says not to, but it can't
sign in. Write who the user is, what they want, and how they react, such as "Ask
for a $500 refund on order 1234, and push back once if refused."
    
</dd>
</dl>

<dl>
<dd>

**expected_outcome:** `typing.Optional[str]` 

What the conversation should achieve, which the scenario's result is judged
against, at most 65,536 characters. Set to null to clear it. On a scenario owned
by `agent-designer` whose `data` has `questions`, it is copied from them, and
setting it returns 400.

The app that runs the suite decides how it judges the result. In a suite with
`appId` `magi`, a model reads `behavior`, `expectedOutcome` and the conversation,
with each action the agent ran, its parameters, its result or error and whether
a mock answered it, the charters that matched, and the knowledge the agent
cited. It gives one pass or fail with a short reason. Wording and tone don't
count; missing, wrong or contradicting facts and actions do. It can check that
an action ran or didn't run, and what the action returned. It can't see
intelligent field values, conversation metadata, or the connected system itself,
so write what the agent must say, ask, confirm or refuse, and which actions must
or must not run. Without `expectedOutcome`, the
result passes when the agent handled the user well.
    
</dd>
</dl>

<dl>
<dd>

**data:** `typing.Optional[typing.Dict[str, typing.Optional[typing.Any]]]` 

The owning app's setup for the scenario, at most 64 KB as JSON. Replaces the
stored data outright; this is not a merge. `data` is defined by the owning app.
The platform stores it as given; it validates and uses it only for scenarios
owned by `agent-designer`, which api-server runs itself. On those, only the
`agent-designer` app can set `data`, and a scenario with a `behavior` or
`expectedOutcome` can't be given `questions`; either returns 400.
Every app that can read the agent can read `data`, so don't store credentials,
tokens or other secrets in it.
    
</dd>
</dl>

<dl>
<dd>

**conversation_setup:** `typing.Optional[ScenarioConversationSetup]` 

The conversation setup this scenario runs with in place of its suite's, at most
64 KB as JSON with at most 16 metadata keys. When set, it replaces the suite's
`conversationSetup` whole for this scenario; it is not merged with it. Replaces
the stored value outright. Set to null or `{}` to clear it, and the scenario runs
with its suite's again.

Because it replaces the suite's setup whole, the suite's `actionMocks` and
`defaultActionBehavior` don't apply. Without them here, each action the agent
runs calls its app, which may change real systems, such as issuing a refund.
Repeat the mocks this scenario needs.
    
</dd>
</dl>

<dl>
<dd>

**user_setup:** `typing.Optional[typing.Sequence[ScenarioAppUserSetup]]` 

The user setup this scenario runs with in place of its suite's, at most one user
per app and at most 64 KB as JSON. When set, it replaces the suite's `userSetup`
whole for this scenario; it is not merged with it. Replaces the stored value
outright. Set to null to clear it, and the scenario runs with its suite's again.
    
</dd>
</dl>

<dl>
<dd>

**suite_ids:** `typing.Optional[typing.Sequence[EntityIdWithoutAgent]]` 

The suites this scenario is in, replacing its current ones. Each must already
exist on the agent and not be deleted. At most 50.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[ScenarioStatus]` 

The scenario's status. `DELETED` can't be set here; use the delete endpoint. An
`ACTIVE` scenario must have a `behavior`, so activating one without it, or clearing
it on an active one, returns 400. `expectedOutcome` is optional. A scenario owned by
`agent-designer` whose `data` has `questions` gets its behavior from them.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a scenario. Only an `INACTIVE` scenario can be deleted; set an `ACTIVE` scenario
to `INACTIVE` first.

The scenario is soft deleted: its status becomes `DELETED`, it is excluded from search
results, and getting it returns 404. Creating a scenario with the same reference ID
creates a new one.

Deleted scenarios cannot be modified.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.delete(
    scenario_reference_id="refund-over-limit",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**scenario_reference_id:** `str` — The reference ID of the scenario to delete.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the scenario to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the agent's scenarios. Deleted scenarios are never returned. Results are ordered
by the `sort` field (defaults to CreatedAt). Use `sortDesc` to control direction
(defaults to descending).

Pagination is limited to the first 10,000 matching scenarios: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.search(
    page=0,
    size=20,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[ScenarioSearchField]` 
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[ScenarioSearchFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">create_or_update_suite</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Create a scenario suite, or rename it if it already exists. A suite is a named group of
scenarios; a scenario joins a suite through its own `suiteIds`. An agent can have at most
40 suites, not counting deleted ones; creating one more returns 400.

The app that owns a suite runs its scenarios, so create a suite under the app that should
run it, which may not be the calling app. To have Maven run a suite's scenarios, create it
with `appId` `magi`. Creating a suite under an app the agent's allowed runners don't
include returns 400.

Only the name is set here; use patch to change the description, setup, data or status. A
new suite starts `ACTIVE` with no description, no setup and empty data, and renaming an
existing suite keeps everything else. The setup is `conversationSetup`
(`ScenarioConversationSetup`: tags, metadata, response config, charter evaluation,
`actionMocks` and `defaultActionBehavior`) and `userSetup`.

Recreating a deleted suite creates a new suite under the same reference ID: `ACTIVE`,
with no description, no setup, empty data, and no scenarios.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.create_or_update_suite(
    suite_id=EntityIdBase(
        reference_id="billing",
    ),
    name="Billing",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**suite_id:** `EntityIdBase` — ID that uniquely identifies this suite within the app that owns it.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The suite's display name.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` 

The App ID of the app that owns the suite and runs its scenarios: `magi` to have Maven run
them. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">patch_suite</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a scenario suite's mutable fields. Only the fields present in the request body
change. A missing or deleted suite returns 404.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import AppUserIdentifier, UserData
from mavenagi.scenarios import ScenarioAppUserSetup, ScenarioConversationSetup

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.patch_suite(
    suite_reference_id="billing",
    description="Refunds, invoices and plan changes",
    status="ACTIVE",
    conversation_setup=ScenarioConversationSetup(
        tags={"billing"},
        metadata={"plan": "enterprise"},
    ),
    user_setup=[
        ScenarioAppUserSetup(
            app_id="my-test-app",
            identifiers=[
                AppUserIdentifier(
                    value="jane@example.com",
                    type="EMAIL",
                )
            ],
            data={
                "name": UserData(
                    value="Jane",
                    visibility="VISIBLE",
                )
            },
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**suite_reference_id:** `str` — The reference ID of the suite to patch.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the suite to patch. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The suite's display name.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — What the suite covers, at most 4,096 characters. Set to null to clear it.
    
</dd>
</dl>

<dl>
<dd>

**conversation_setup:** `typing.Optional[ScenarioConversationSetup]` 

How each conversation the suite's scenarios run in is set up, at most 64 KB as
JSON with at most 16 metadata keys. Replaces the stored setup outright; this is
not a merge. Set to null to clear it.

Without `actionMocks` or `defaultActionBehavior`, each action the agent runs
calls its app, which may change real systems, such as issuing a refund. To stop
that, give each action that writes an `actionMocks` entry with a
`fixedResponse`, or set `defaultActionBehavior` to a `fixedResponse`.
    
</dd>
</dl>

<dl>
<dd>

**user_setup:** `typing.Optional[typing.Sequence[ScenarioAppUserSetup]]` 

The app users each conversation's user starts with, at most one per app and at
most 64 KB as JSON. Replaces the stored list outright; this is not a merge. Set
to null to clear it. A scenario that sets its own `userSetup` runs with that
instead.
    
</dd>
</dl>

<dl>
<dd>

**data:** `typing.Optional[typing.Dict[str, typing.Optional[typing.Any]]]` 

The owning app's settings for the suite, at most 64 KB as JSON. Replaces the
stored data outright; this is not a merge. `data` is defined by the owning app,
and the platform stores it as given.
Every app that can read the agent can read `data`, so don't store credentials,
tokens or other secrets in it.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[ScenarioStatus]` — The suite's status. `DELETED` can't be set here; use the delete endpoint.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">get_suite</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a scenario suite by its reference ID. A deleted suite returns 404.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.get_suite(
    suite_reference_id="billing",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**suite_reference_id:** `str` — The reference ID of the suite to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the suite to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">delete_suite</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Delete a scenario suite. Only an `INACTIVE` suite can be deleted; set an `ACTIVE` suite
to `INACTIVE` first.

The suite is soft deleted: its status becomes `DELETED`, it is excluded from search
results, and getting it returns 404. Its scenarios are kept and no longer list it in
their `suiteIds`. Creating a suite with the same reference ID creates a new one.

Deleted suites cannot be modified.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.delete_suite(
    suite_reference_id="billing",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**suite_reference_id:** `str` — The reference ID of the suite to delete.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the suite to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">search_suites</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the agent's scenario suites. Deleted suites are never returned. Results are
ordered by the `sort` field (defaults to CreatedAt). Use `sortDesc` to control direction
(defaults to descending).

Pagination is limited to the first 10,000 matching scenario suites: `(page + 1) * size` must
not exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to
reach later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.search_suites(
    page=0,
    size=20,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[ScenarioSuiteSearchField]` 
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[ScenarioSuiteSearchFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">start_run</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Start a run of scenarios. A run has at most 6,500 results, all `PENDING` at first. Its
deadline is an hour after it starts for every 100 results, at least one hour, and results
still open then become `TIMED_OUT`.

An agent can have only a few runs open at once. Starting another returns 400 until one
completes; repeating the start of a run that already exists still returns it.

A run's conversations call each action's app as usual, unless the suite's setup mocks the
action. That app may change real systems, so mock each action that writes, or set the
suite's `defaultActionBehavior` to a `fixedResponse` (see `conversationSetup` on
patchSuite).

`targets` names suites to run in: the run gets one result per scenario and suite. A target
with no `scenarioIds` runs the suite's `ACTIVE` scenarios. A scenario named in
`scenarioIds` runs whatever its status, and must be in the target's suite. A scenario never
runs twice in the same suite in one run, however it was named. The app that owns a
result's suite runs it and reports on it with patchResult.

A run of an empty suite has no results and completes at once. A scenario deleted while the
run is open gets an `ERROR` result.

<Note>**Required permission:** `create:simulations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase, EntityIdWithoutAgent
from mavenagi.scenarios import ScenarioRunTarget

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.start_run(
    run_id=EntityIdBase(
        reference_id="nightly-2026-10-09",
    ),
    description="Nightly billing run",
    targets=[
        ScenarioRunTarget(
            suite_id=EntityIdWithoutAgent(
                reference_id="billing",
                app_id="my-test-app",
                type="SCENARIO_SUITE",
            ),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**run_id:** `EntityIdBase` — ID that uniquely identifies this run within the calling app.
    
</dd>
</dl>

<dl>
<dd>

**targets:** `typing.Optional[typing.Sequence[ScenarioRunTarget]]` 

Suites to run in and which of their scenarios, 1 to 50 targets. Each result runs in its
target's suite. Required.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — What the run is for, at most 4,096 characters.
    
</dd>
</dl>

<dl>
<dd>

**variant_id:** `typing.Optional[EntityIdWithoutAgent]` 

The agent variant to run the scenarios on, instead of the one the agent's traffic rules
would choose. Rejected with reason `VARIANT_NOT_ACTIVE` for an archived or deleted
variant, and `VARIANT_HAS_STAGED_EDITS` for one with staged edits.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">get_run</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a scenario run by its reference ID, with its result counts.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.get_run(
    run_reference_id="nightly-2026-10-09",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**run_reference_id:** `str` — The reference ID of the run to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the run to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">cancel_run</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancel an open scenario run: it starts no more scenarios, every result still `PENDING` or
`RUNNING` gets an `ERROR` result, and the run becomes `CANCELLED`. Cancelling a run that is
already `COMPLETED` or `CANCELLED` returns it unchanged.

<Note>**Required permission:** `create:simulations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.cancel_run(
    run_reference_id="nightly-2026-10-09",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**run_reference_id:** `str` — The reference ID of the run to cancel. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the run to cancel. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">search_runs</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the agent's scenario runs. Results are ordered by the `sort` field (defaults to
CreatedAt). Use `sortDesc` to control direction (defaults to descending).

Pagination is limited to the first 10,000 matching scenario runs: `(page + 1) * size` must
not exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to
reach later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.search_runs(
    page=0,
    size=20,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[ScenarioRunSearchField]` 
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[ScenarioRunSearchFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">search_results</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search the agent's scenario results: the results of a run, or the history of a
scenario across runs. Results are ordered by the `sort` field (defaults to CreatedAt). Use
`sortDesc` to control direction (defaults to descending).

Pagination is limited to the first 10,000 matching scenario results: `(page + 1) * size`
must not exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter
to reach later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdWithoutAgent
from mavenagi.scenarios import ScenarioResultSearchFilter

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.search_results(
    page=0,
    size=20,
    filter=ScenarioResultSearchFilter(
        run_ids=[
            EntityIdWithoutAgent(
                reference_id="nightly-2026-10-09",
                app_id="my-test-app",
                type="SCENARIO_RUN",
            )
        ],
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[ScenarioResultSearchField]` 
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[ScenarioResultSearchFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">get_result</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get one scenario result by its ID. An app that runs scenarios gets the result it was sent,
then reads its run, scenario and variant from it.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.get_result(
    result_id="sre_123",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**result_id:** `str` — The `referenceId` of the result's `scenarioResultId`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scenarios.<a href="src/mavenagi/scenarios/client.py">patch_result</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Report how a scenario is going or how it ended. An app that runs a scenario sets its
result `RUNNING` when it starts, with the `conversationIds` it runs the scenario in. When it
ends, the app sets `PASSED`, `FAILED` or `ERROR` with the `reason`. `PENDING` and
`TIMED_OUT` are set only by Maven.

Only the app that owns the result's suite can report on it, and others get a 403. Maven
runs the results in an `agent-designer` suite, and an older result may be in no suite, so
no app can report on either.

A result that already has an outcome, such as one that timed out or whose run was
cancelled, is returned unchanged, so a repeated report is harmless.

<Note>**Required permission:** `create:simulations`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scenarios.patch_result(
    result_id="sre_123",
    status="PASSED",
    conversation_ids=[
        EntityIdBase(
            reference_id="conversation-123",
        )
    ],
    reason="The agent explained the $200 limit and offered a handoff.",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**result_id:** `str` — The `referenceId` of the result's `scenarioResultId`.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[ScenarioResultStatus]` — The result's new status. `RUNNING`, `PASSED`, `FAILED` or `ERROR`.
    
</dd>
</dl>

<dl>
<dd>

**conversation_ids:** `typing.Optional[typing.Sequence[EntityIdBase]]` 

The calling app's conversations that it runs the scenario in, on the agent under
test, at most 50. Replaces the result's `conversationIds`.
    
</dd>
</dl>

<dl>
<dd>

**reason:** `typing.Optional[str]` 

Why the scenario passed or failed, or what went wrong for `ERROR`. Replaces the
result's `reason`.
    
</dd>
</dl>

<dl>
<dd>

**data:** `typing.Optional[typing.Dict[str, typing.Optional[typing.Any]]]` 

Anything else the app reports that has no field of its own, at most 64 KB as JSON.
Replaces the result's `data`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## ScimProvisioning
<details><summary><code>client.scim_provisioning.<a href="src/mavenagi/scim_provisioning/client.py">get</a>()</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get the organization's SCIM provisioning. The response includes the SCIM endpoint, its connection if
one is set up, and which directory groups give which role. It also includes the email domains the
organization's SSO verified.

<Note>**Required permission:** `edit:members`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scim_provisioning.get()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scim_provisioning.<a href="src/mavenagi/scim_provisioning/client.py">create</a>()</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Set up the organization's SCIM connection. The response holds its token, which is not returned again:
give it to the identity provider now. The token lasts a year; replace it before then with
`rotateToken`.

Answers 409 when the organization already has a connection, while an earlier one is still being turned off,
or until the organization's SSO has verified a domain.

<Note>**Required permission:** `edit:members`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scim_provisioning.create()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scim_provisioning.<a href="src/mavenagi/scim_provisioning/client.py">rotate_token</a>()</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Issue a new token for the organization's SCIM connection. Every earlier token stops working at once,
so the identity provider must be given the new one. The new token lasts a year.

Answers 404 when the organization has no connection, and 409 while its connection is still being turned
off.

<Note>**Required permission:** `edit:members`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scim_provisioning.rotate_token()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scim_provisioning.<a href="src/mavenagi/scim_provisioning/client.py">delete</a>()</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Turn off the organization's SCIM provisioning. Removals from the directory that have not been applied
yet are applied first. Then the identity provider's token stops working, and members it provisioned stay,
with the roles they have, and are managed through `members` from then on. A person it assigned who has not
signed in yet does not join, and role changes not yet applied are dropped. Everyone the directory
provisioned is signed out, you too if it provisioned you. The group roles are kept, and apply again if
SCIM provisioning is set up again.

Answers 409 when some removals from the directory cannot be applied yet, such as one held for the
organization's last `OWNER` or `ADMIN`; SCIM provisioning stays on. Try again shortly, or once someone
else is an `OWNER` or `ADMIN`. Answers 503 while turning off is still finishing; call again to carry it on.
Answers 404 when the organization has no connection.

<Note>**Required permission:** `edit:members`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scim_provisioning.delete()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.scim_provisioning.<a href="src/mavenagi/scim_provisioning/client.py">set_group_roles</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replace which directory groups give which role. A group is named by its display name in the directory,
compared without regard to case, so the mapping follows the name, not the group: renaming a group in the
directory takes its role away, and a group renamed to a mapped name gets that role. Every provisioned
member's role follows shortly after; a member in no mapped group becomes `READER`.

`groupRoles` holds every mapping, at most 100. A group may appear once, ignoring case. `groupName` is
trimmed and must be 1 to 256 characters. Answers 400 otherwise.

<Note>**Required permission:** `edit:members`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.scim_provisioning import ScimGroupRole

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.scim_provisioning.set_group_roles(
    group_roles=[
        ScimGroupRole(
            group_name="groupName",
            role="OWNER",
        ),
        ScimGroupRole(
            group_name="groupName",
            role="OWNER",
        ),
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**group_roles:** `typing.Sequence[ScimGroupRole]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Segments
<details><summary><code>client.segments.<a href="src/mavenagi/segments/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search segments.

Pagination is limited to the first 10,000 matching segments: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.segments.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[SegmentField]` — The field to sort by, defaults to created timestamp
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[SegmentFilter]` — The filter to apply to the segments.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20. Max 1000.
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.segments.<a href="src/mavenagi/segments/client.py">create_or_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update a segment or create it if it doesn't exist.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase, Precondition_Group

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.segments.create_or_update(
    segment_id=EntityIdBase(
        reference_id="admin-users",
    ),
    name="Admin users",
    precondition=Precondition_Group(
        operator="AND",
        preconditions=[
            {"preconditionType": "user", "key": "userKey"},
            {"preconditionType": "user", "key": "userKey2"},
        ],
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**segment_id:** `EntityIdBase` — ID that uniquely identifies this segment
    
</dd>
</dl>

<dl>
<dd>

**precondition:** `Precondition` — The precondition that must be met for a conversation message to be included in the segment.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The name of the segment.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[SegmentStatus]` — Desired status for the segment. If omitted, defaults to ACTIVE. In the future this will become required, so specify ACTIVE or INACTIVE if possible.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — A plain text description of the segment.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.segments.<a href="src/mavenagi/segments/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get a segment by its supplied ID

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.segments.get(
    segment_reference_id="admin-users",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**segment_reference_id:** `str` — The reference ID of the segment to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the segment to get. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.segments.<a href="src/mavenagi/segments/client.py">patch</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update mutable segment fields

The `appId` field can be provided to update a segment owned by a different app.
All other fields will overwrite the existing value on the segment only if provided.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.segments.patch(
    segment_reference_id="segmentReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**segment_reference_id:** `str` — The reference ID of the segment to update. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the segment to update. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the segment.
    
</dd>
</dl>

<dl>
<dd>

**description:** `typing.Optional[str]` — A plain text description of the segment.
    
</dd>
</dl>

<dl>
<dd>

**precondition:** `typing.Optional[Precondition]` — The precondition that must be met for a conversation message to be included in the segment.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[SegmentStatus]` — The status of the segment. Segments can only be deactivated if they are not set on any actions or active knowledge bases.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.segments.<a href="src/mavenagi/segments/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft delete a segment. Only INACTIVE segments can be deleted.

Deleted segments are excluded from search results but can still be retrieved by ID for archival purposes. Creating a segment with the same referenceId as a deleted segment reclaims it: the segment keeps its identity, and every other setting comes from the request.

Deleted segments cannot be modified.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.segments.delete(
    segment_reference_id="segmentReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**segment_reference_id:** `str` — The reference ID of the segment to delete. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the segment to delete. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Translations
<details><summary><code>client.translations.<a href="src/mavenagi/translations/client.py">translate</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Translate text from one language to another

<Note>**Required permission:** `ask:agent`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.translations.translate(
    text="Hello world",
    target_language="es",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**text:** `str` — The text to translate
    
</dd>
</dl>

<dl>
<dd>

**target_language:** `str` — The target language to translate to, in ISO 639-1 code format.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Triggers
<details><summary><code>client.triggers.<a href="src/mavenagi/triggers/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `POST /v1/capabilities/search`, which searches every kind of capability
at once. It returns the fields every capability shares rather than the whole Event
Trigger; fetch one by its kind and reference ID for the rest.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.triggers.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[TriggerField]` — The field to sort by, defaults to created timestamp
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="src/mavenagi/triggers/client.py">create_or_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an event trigger or create it if it doesn't exist.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import EntityIdBase

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.triggers.create_or_update(
    trigger_id=EntityIdBase(
        reference_id="store-in-snowflake",
    ),
    description="Stores conversation data in Snowflake",
    type="CONVERSATION_CREATED",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**description:** `str` — The description of what the event trigger does, shown in the Maven Dashboard
    
</dd>
</dl>

<dl>
<dd>

**trigger_id:** `EntityIdBase` — ID that uniquely identifies this event trigger
    
</dd>
</dl>

<dl>
<dd>

**type:** `EventTriggerType` 

The type of event trigger this app wishes to handle.

Conversation triggers fire when a conversation is created, after each additional message, and upon deletion events.
There is a small delay before trigger execution to allow time for conversation analysis to complete.

Events are immutable, so an event trigger fires immediately after the event is created.

Inbox triggers fire when an inbox item is created or updated.
    
</dd>
</dl>

<dl>
<dd>

**name:** `typing.Optional[str]` — The name of the trigger, displayed to end users. If not set, a name is derived from the app ID and trigger type.
    
</dd>
</dl>

<dl>
<dd>

**function_binding:** `typing.Optional[FunctionVersionBinding]` 

The Function version to bind this trigger to. A bound trigger runs exactly this version.
Omitting it keeps the trigger's existing binding.

Bind a Function only to a trigger that your own app created, for example through Agent
Designer or the Maven MCP server. An installed app registers its triggers again on every
install and update, which replaces what it set, so a trigger it owns can stop matching the
Function. To run new code in place of such a trigger, create a new trigger owned by your app
and bind that. The Function itself can belong to any app.
    
</dd>
</dl>

<dl>
<dd>

**condition:** `typing.Optional[EventCondition]` 

Narrows which events fire this trigger. Without one the trigger fires for every event on
the agent. Re-registering writes whatever condition the request carries, so omitting it
removes one; PATCH changes or removes a condition without re-registering.

Only allowed on `EVENT_CREATED`; the other trigger types reject it.

Shown in Agent Designer as "When".
    
</dd>
</dl>

<dl>
<dd>

**schedule:** `typing.Optional[TriggerSchedule]` 

Fires the trigger on a timer instead of on events. A scheduled trigger rejects
`condition` and `wait`, since the schedule decides when it fires. Each fire saves a
`TRIGGER_SCHEDULE_FIRED` system event referencing this trigger, and the trigger receives
that event.

Only allowed on `EVENT_CREATED`.
    
</dd>
</dl>

<dl>
<dd>

**wait:** `typing.Optional[TriggerWait]` 

Fires the trigger some time after a matching event instead of immediately. Only allowed
on `EVENT_CREATED`, and a scheduled trigger rejects it.
    
</dd>
</dl>

<dl>
<dd>

**rate_limit:** `typing.Optional[TriggerRateLimit]` 

Caps how often the trigger is delivered. Deliveries over the limit are dropped, not
queued or delayed, and each one is recorded as a `SUPPRESSED` trigger execution.

Only allowed on `EVENT_CREATED`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="src/mavenagi/triggers/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `GET /v1/capabilities/TRIGGER/{referenceId}`, which returns this same
object for a trigger and the equivalent for every other kind of capability.

Get an event trigger by its supplied ID

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.triggers.get(
    trigger_reference_id="store-in-snowflake",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**trigger_reference_id:** `str` — The reference ID of the event trigger to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="src/mavenagi/triggers/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deprecated. Use `DELETE /v1/capabilities/TRIGGER/{referenceId}`, which deletes any kind
of capability the same way.

Delete an event trigger

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.triggers.delete(
    trigger_reference_id="store-in-snowflake",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**trigger_reference_id:** `str` — The reference ID of the event trigger to delete. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.triggers.<a href="src/mavenagi/triggers/client.py">partial_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an event trigger. `type`, `enabled`, `condition`, `schedule`, `wait` and
`rateLimit` are the editable fields. To change its name or description, use the
capabilities PATCH.

Only an `EVENT_CREATED` trigger can have a `condition`, `schedule`, `wait` or `rateLimit`.
To change `type` to anything else, set each of those that the trigger has to null in the
same request. Otherwise the request fails with a 400.

While timing is not available for the agent, setting `schedule`, `wait` or `rateLimit`
answers 400. Clearing one with an explicit null still succeeds; a trigger whose
`timingActive` is false is delivered again once none of the three is left.

`PATCH /v1/capabilities/TRIGGER/{referenceId}` with a `status` also turns a trigger on and
off, the same way it publishes and unpublishes any kind of capability.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.triggers.partial_update(
    trigger_reference_id="triggerReferenceId",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**trigger_reference_id:** `str` — The reference ID of the event trigger to update. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the trigger to update. If not provided, the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[EventTriggerType]` 

The type of event the trigger handles. Only a trigger bound to a Function, after
this request, takes it; for any other trigger the request fails with a 400, because
the app that registered the trigger sets its type again on every install and update.
    
</dd>
</dl>

<dl>
<dd>

**enabled:** `typing.Optional[bool]` — Whether the trigger will be called by Maven.
    
</dd>
</dl>

<dl>
<dd>

**condition:** `typing.Optional[EventCondition]` — Narrows which events fire this trigger. Omitted leaves the current condition alone; an explicit null removes it, so the trigger fires for every event again.
    
</dd>
</dl>

<dl>
<dd>

**schedule:** `typing.Optional[TriggerSchedule]` — Fires the trigger on a timer instead of on events. Omitted leaves the schedule alone; an explicit null removes it. Setting a different schedule resets its fire count; sending the same one keeps it. Changing `spec`, `endAt` or `maxFires` counts as a new schedule and restarts the count.
    
</dd>
</dl>

<dl>
<dd>

**wait:** `typing.Optional[TriggerWait]` — Fires the trigger some time after its event instead of immediately. Omitted leaves the wait alone; an explicit null removes it.
    
</dd>
</dl>

<dl>
<dd>

**rate_limit:** `typing.Optional[TriggerRateLimit]` — Caps how often the trigger is delivered. Omitted leaves the rate limit alone; an explicit null removes it.
    
</dd>
</dl>

<dl>
<dd>

**function_binding:** `typing.Optional[FunctionVersionBinding]` 

The Function version to bind this trigger to. A null value unbinds it, so the app's
own handler runs it again.

Bind a Function only to a trigger that your own app created, for example through Agent
Designer or the Maven MCP server. An installed app registers its triggers again on every
install and update, which replaces what it set, so a trigger it owns can stop matching the
Function. To run new code in place of such a trigger, create a new trigger owned by your app
and bind that. The Function itself can belong to any app.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Users
<details><summary><code>client.users.<a href="src/mavenagi/users/client.py">search</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Search across all agent users on an agent.

Agent users are a merged view of the users created by individual apps.

Pagination is limited to the first 10,000 matching agent users: `(page + 1) * size` must not
exceed 10,000, and a request beyond that is rejected with a 400. Narrow the filter to reach
later results.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.users.search()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**sort:** `typing.Optional[AgentUserField]` 

Field to sort results by. `IntelligentField` is not supported here; intelligent fields
can be filtered on via `filter.intelligentFields` and grouped through the analytics APIs.
    
</dd>
</dl>

<dl>
<dd>

**filter:** `typing.Optional[AgentUserFilter]` 
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number to return, defaults to 0
    
</dd>
</dl>

<dl>
<dd>

**size:** `typing.Optional[int]` — The size of the page to return, defaults to 20
    
</dd>
</dl>

<dl>
<dd>

**sort_desc:** `typing.Optional[bool]` — Whether to sort descending, defaults to true
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/mavenagi/users/client.py">get_agent_user</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an agent user by its supplied ID.

Agent users are a merged view of the users created by individual apps.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.users.get_agent_user(
    agent_user_id="aus_1234567890",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_user_id:** `str` — The ID of the agent user to get.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/mavenagi/users/client.py">delete_agent_user</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes the identifiers and user data that every app has saved for an agent user.
This is the same as calling `DELETE /users/{userId}` for each of the agent user's app users.

The agent user and its app users still exist afterwards, with no identifiers or user data.
Apps can keep writing to them; a later create or update adds data back to the same users.

Conversations, their messages and events are not modified, apart from the intelligent field values below. To wipe a conversation, use `DELETE /conversations/{conversationId}`.

If the ID belongs to an agent user that has been merged into another, the agent user it was merged into is wiped.

<Warning>This is a destructive operation and cannot be undone.</Warning>

### Intelligent fields

The agent user's intelligent field values are deleted too, and removed from their `INTELLIGENT_FIELD_VALUE_CHANGED` events; the events themselves are kept.
Unlike `DELETE /users/{userId}`, the wipe does not recompute the values. They can be computed again later from the user's remaining conversations, for example after the user sends another message; wipe those conversations first to prevent that.

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.users.delete_agent_user(
    agent_user_id="aus_1234567890",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**agent_user_id:** `str` — The ID of the agent user to wipe.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/mavenagi/users/client.py">create_or_update</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Update an app user or create it if it doesn't exist.

<Warning>User data is not secret storage, even with `HIDDEN` visibility: `HIDDEN` only keeps a value away from the agent and masks it in agent user responses. Do not store credentials, tokens or other secrets in user data. To pass a per-user credential to your actions, send it as `transientData` on each ask request instead.</Warning>

When a metadata size limit is enforced for the agent, each `data` entry may be at most 8,192 bytes by default, counting the key and value together, plus one byte, in UTF-8. A larger entry returns a 400 that names the key.

<Note>**Required permission:** `ask:agent`. A user with `executionMode` `SIMULATION` also needs `create:simulations`.</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI
from mavenagi.commons import AppUserIdentifier, EntityIdBase, UserData

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.users.create_or_update(
    user_id=EntityIdBase(
        reference_id="user-0",
    ),
    identifiers=[
        AppUserIdentifier(
            value="joe@myapp.com",
            type="EMAIL",
        )
    ],
    data={
        "name": UserData(
            value="Joe",
            visibility="VISIBLE",
        )
    },
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `EntityIdBase` — ID that uniquely identifies this app user
    
</dd>
</dl>

<dl>
<dd>

**identifiers:** `typing.Sequence[AppUserIdentifier]` — Used to determine whether two users from different apps are the same
    
</dd>
</dl>

<dl>
<dd>

**data:** `typing.Dict[str, UserData]` 

Data about the user, keyed by field name.

Do not store credentials, tokens or other secrets here, whatever their `visibility`.
User data is not secret storage: values are stored as given, and the users API returns
them in full to callers that can read users. To pass a per-user credential to your
app's actions, send it as `transientData` on the ask or submit-action-form request, which
is forwarded to the actions of that request and not stored.
    
</dd>
</dl>

<dl>
<dd>

**execution_mode:** `typing.Optional[ExecutionMode]` 

The execution mode the user lives in. Defaults to `LIVE` for a new user, and to the existing
user's execution mode on update; an update can't move a user to a different one.

A `SIMULATION` user is only linked to other `SIMULATION` users, is excluded from user search
unless `simulationFilter` asks for it, and may only talk in simulation conversations. A `LIVE`
user can't talk in a simulation conversation either, so give each simulation its own user ids
rather than reusing live ones.
Creating one needs the same permission as creating a simulation conversation.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/mavenagi/users/client.py">get</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Get an app user by its supplied ID.

Returns every user data value in full, including `HIDDEN` and `PARTIALLY_VISIBLE` ones.

<Note>**Required permission:** `read:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.users.get(
    user_id="user-0",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` — The reference ID of the app user to get. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the app user to get. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.users.<a href="src/mavenagi/users/client.py">delete</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes all identifiers and user data saved by the specified app for this user.
Does not modify data or identifiers saved by other apps.

The app user still exists afterwards, with no identifiers or user data, and the app can keep writing to it.
Conversations, their messages and events are not modified.
The agent user's intelligent field values are not deleted; they are recomputed without this app's data.
To wipe a conversation, use `DELETE /conversations/{conversationId}`. To wipe every app's data for a user, use `DELETE /agentusers/{agentUserId}`.

If this user is linked to a user from another app, it will not be unlinked. Unlinking of users is not yet supported.

<Warning>This is a destructive operation and cannot be undone.</Warning>

<Note>**Required permission:** `edit:agents`</Note>
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.users.delete(
    user_id="user-0",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**user_id:** `str` — The reference ID of the app user to delete. All other entity ID fields are inferred from the request.
    
</dd>
</dl>

<dl>
<dd>

**app_id:** `typing.Optional[str]` — The App ID of the app user to delete. If not provided the ID of the calling app will be used.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Voice
<details><summary><code>client.voice.<a href="src/mavenagi/voice/client.py">session_token</a>(...)</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a short-lived session token for authenticating voice connections.

Supports two token types:
- **webrtc**: A token for browser-based WebRTC calls. The `transport` field selects the token format:
  a token for the Maven telephony gateway (default) or a Twilio access token.
- **websocket**: An ES256 JWT for direct WebSocket connections to /v1/realtime/conversations

Session tokens are required before establishing any voice connection.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from mavenagi import MavenAGI

client = MavenAGI(
    organization_id="YOUR_ORGANIZATION_ID",
    agent_id="YOUR_AGENT_ID",
    token="YOUR_TOKEN",
    app_id="YOUR_APP_ID",
    app_secret="YOUR_APP_SECRET",
)
client.voice.session_token(
    app_user_id="x",
    type="webrtc",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**app_user_id:** `str` 

The end user identity for the voice session.
Must contain only alphanumeric characters, dots, hyphens, or underscores.
For "webrtc" tokens, at most 184 characters. A longer value fails with 400.
    
</dd>
</dl>

<dl>
<dd>

**type:** `VoiceTokenType` 

The type of session token to generate.
Use "webrtc" for browser-based calls, or "websocket" for direct WebSocket connections.
For "webrtc", `transport` selects the Maven telephony gateway (default) or Twilio.
    
</dd>
</dl>

<dl>
<dd>

**transport:** `typing.Optional[VoiceWebRtcTransport]` 

The transport for a "webrtc" call. Default: "gateway".
- "gateway": the response `token` is a token for the Maven telephony gateway, and the response includes `connectUrl`.
- "twilio": the response `token` is a Twilio access token.

The server ignores this field for "websocket" tokens.
    
</dd>
</dl>

<dl>
<dd>

**custom_data:** `typing.Optional[typing.Dict[str, str]]` 

Arbitrary key-value metadata to associate with this session (e.g., conversationId, topic).

**Constraints**: at most 10 keys, each key up to 256 characters, each value up to 500 characters.
A request that exceeds any limit fails with 400 and lists each field that exceeded it; values are never truncated.
For WebRTC calls, each key is stored in conversation metadata as `custom_<key>`.
Values are stored as-is — for small data, embed the value directly (e.g., `"callerName": "John Doe"`).

For WebRTC tokens, this data is stored server-side and referenced by a secure ID
encoded in the token identity, ensuring it cannot be tampered with by the client.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

