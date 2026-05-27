# Reference
## Identity
<details><summary><code>client.Identity.ListAccounts() -> *boltixgo.ListAccountsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all accounts in the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Identity.ListAccounts(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Identity.CreateAccount(request) -> *boltixgo.IdentityAccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new account in the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateAccountInputBody{
        Email: "email",
        Password: "password",
    }
client.Identity.CreateAccount(
        context.TODO(),
        request,
    )
}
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

**displayName:** `*string` — Optional display name
    
</dd>
</dl>

<dl>
<dd>

**email:** `string` — Account email address
    
</dd>
</dl>

<dl>
<dd>

**password:** `string` — Account password (min 8 characters)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Identity.GetProfile() -> *boltixgo.IdentityAccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the authenticated user's profile.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Identity.GetProfile(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Identity.UpdateProfile(request) -> *boltixgo.IdentityAccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the authenticated user's profile.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateProfileInputBody{}
client.Identity.UpdateProfile(
        context.TODO(),
        request,
    )
}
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

**displayName:** `*string` — New display name
    
</dd>
</dl>

<dl>
<dd>

**email:** `*string` — New email address
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Webhooks
<details><summary><code>client.Webhooks.ListActions() -> *boltixgo.ListActionsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all webhook actions for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Webhooks.ListActions(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Webhooks.CreateAction(request) -> *boltixgo.ActionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new webhook action.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateActionInputBody{
        ActionType: "action_type",
        Name: "name",
    }
client.Webhooks.CreateAction(
        context.TODO(),
        request,
    )
}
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

**actionType:** `string` — Type of action
    
</dd>
</dl>

<dl>
<dd>

**config:** `any` — Action configuration
    
</dd>
</dl>

<dl>
<dd>

**displayOrder:** `*int64` — Display ordering index (defaults to 0)
    
</dd>
</dl>

<dl>
<dd>

**icon:** `*string` — Optional icon identifier
    
</dd>
</dl>

<dl>
<dd>

**isActive:** `*bool` — Whether the action is active (defaults to true)
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Action name
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Webhooks.GetAction(ID) -> *boltixgo.ActionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single action by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetActionWebhooksRequest{
        ID: "id",
    }
client.Webhooks.GetAction(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Action ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Webhooks.UpdateAction(ID, request) -> *boltixgo.ActionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing action.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateActionInputBody{
        ID: "id",
    }
client.Webhooks.UpdateAction(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Action ID
    
</dd>
</dl>

<dl>
<dd>

**actionType:** `*string` — Type of action
    
</dd>
</dl>

<dl>
<dd>

**config:** `any` — Action configuration
    
</dd>
</dl>

<dl>
<dd>

**displayOrder:** `*int64` — Display ordering index
    
</dd>
</dl>

<dl>
<dd>

**icon:** `*string` — Optional icon identifier
    
</dd>
</dl>

<dl>
<dd>

**isActive:** `*bool` — Whether the action is active
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Action name
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Webhooks.DeleteAction(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes an action.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.DeleteActionWebhooksRequest{
        ID: "id",
    }
client.Webhooks.DeleteAction(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Action ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Webhooks.List() -> *boltixgo.ListWebhooksOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all outgoing webhooks for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Webhooks.List(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Webhooks.Create(request) -> *boltixgo.WebhookResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new outgoing webhook.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateWebhookInputBody{
        Name: "name",
        URL: "url",
    }
client.Webhooks.Create(
        context.TODO(),
        request,
    )
}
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

**events:** `any` — Event types this webhook subscribes to
    
</dd>
</dl>

<dl>
<dd>

**headers:** `any` — Custom HTTP headers sent with deliveries
    
</dd>
</dl>

<dl>
<dd>

**isActive:** `*bool` — Whether the webhook is active (defaults to true)
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Webhook name
    
</dd>
</dl>

<dl>
<dd>

**secret:** `*string` — Optional signing secret
    
</dd>
</dl>

<dl>
<dd>

**url:** `string` — Destination URL
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Webhooks.Get(ID) -> *boltixgo.WebhookResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single webhook by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetWebhooksRequest{
        ID: "id",
    }
client.Webhooks.Get(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Webhook ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Webhooks.Update(ID, request) -> *boltixgo.WebhookResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing webhook.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateWebhookInputBody{
        ID: "id",
    }
client.Webhooks.Update(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Webhook ID
    
</dd>
</dl>

<dl>
<dd>

**events:** `any` — Event types this webhook subscribes to
    
</dd>
</dl>

<dl>
<dd>

**headers:** `any` — Custom HTTP headers sent with deliveries
    
</dd>
</dl>

<dl>
<dd>

**isActive:** `*bool` — Whether the webhook is active
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Webhook name
    
</dd>
</dl>

<dl>
<dd>

**secret:** `*string` — Optional signing secret
    
</dd>
</dl>

<dl>
<dd>

**url:** `*string` — Destination URL
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Webhooks.Delete(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes a webhook.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.DeleteWebhooksRequest{
        ID: "id",
    }
client.Webhooks.Delete(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Webhook ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Webhooks.Test(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a test payload to a webhook.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.TestWebhooksRequest{
        ID: "id",
    }
client.Webhooks.Test(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Webhook ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Auth
<details><summary><code>client.Auth.Login(request) -> *boltixgo.LoginOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Authenticates a user and returns access and refresh tokens.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.LoginInputBody{
        Email: "email",
        Password: "password",
    }
client.Auth.Login(
        context.TODO(),
        request,
    )
}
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

**email:** `string` — User email address
    
</dd>
</dl>

<dl>
<dd>

**password:** `string` — User password
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Auth.Refresh(request) -> *boltixgo.RefreshOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Exchanges a refresh token for new access and refresh tokens.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.RefreshInputBody{
        RefreshToken: "refresh_token",
    }
client.Auth.Refresh(
        context.TODO(),
        request,
    )
}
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

**refreshToken:** `string` — JWT refresh token
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Auth.Register(request) -> *boltixgo.RegisterOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new account in the specified organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.RegisterInputBody{
        Email: "email",
        OrganizationName: "organization_name",
        Password: "password",
    }
client.Auth.Register(
        context.TODO(),
        request,
    )
}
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

**displayName:** `*string` — Optional display name
    
</dd>
</dl>

<dl>
<dd>

**email:** `string` — Account email address
    
</dd>
</dl>

<dl>
<dd>

**organizationName:** `string` — Organization name for the new account
    
</dd>
</dl>

<dl>
<dd>

**password:** `string` — Account password (min 8 characters)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Automation
<details><summary><code>client.Automation.GetConfig() -> *boltixgo.AutomationConfigResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the automation configuration for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetConfigAutomationRequest{}
client.Automation.GetConfig(
        context.TODO(),
        request,
    )
}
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

**channel:** `*string` — Optional channel name to get channel-specific config
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Automation.UpdateConfig(request) -> *boltixgo.AutomationConfigResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates or updates the automation configuration.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateConfigInputBody{}
client.Automation.UpdateConfig(
        context.TODO(),
        request,
    )
}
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

**aiEnabled:** `*bool` — Whether AI assistance is enabled
    
</dd>
</dl>

<dl>
<dd>

**aiModel:** `*string` — AI model identifier
    
</dd>
</dl>

<dl>
<dd>

**aiProvider:** `*string` — AI provider name
    
</dd>
</dl>

<dl>
<dd>

**aiSystemPrompt:** `*string` — System prompt for AI
    
</dd>
</dl>

<dl>
<dd>

**allowQueuePickup:** `*bool` — Whether agents can pick up queued conversations
    
</dd>
</dl>

<dl>
<dd>

**assignToSameAgent:** `*bool` — Whether to assign to the same agent on re-contact
    
</dd>
</dl>

<dl>
<dd>

**businessHours:** `any` — Business hours schedule
    
</dd>
</dl>

<dl>
<dd>

**businessHoursEnabled:** `*bool` — Whether business hours are enforced
    
</dd>
</dl>

<dl>
<dd>

**channelName:** `*string` — Optional channel name scope
    
</dd>
</dl>

<dl>
<dd>

**defaultResponse:** `*string` — Default response message
    
</dd>
</dl>

<dl>
<dd>

**enabled:** `*bool` — Whether automation is enabled
    
</dd>
</dl>

<dl>
<dd>

**excludedNumbers:** `any` — Phone numbers excluded from automation
    
</dd>
</dl>

<dl>
<dd>

**fallbackButtons:** `any` — Fallback button definitions
    
</dd>
</dl>

<dl>
<dd>

**fallbackMessage:** `*string` — Fallback message when no rule matches
    
</dd>
</dl>

<dl>
<dd>

**greetingButtons:** `any` — Greeting button definitions
    
</dd>
</dl>

<dl>
<dd>

**outOfHoursMessage:** `*string` — Message sent outside business hours
    
</dd>
</dl>

<dl>
<dd>

**sessionTimeoutMins:** `*int64` — Session timeout in minutes
    
</dd>
</dl>

<dl>
<dd>

**slaEnabled:** `*bool` — Whether SLA tracking is enabled
    
</dd>
</dl>

<dl>
<dd>

**slaResolutionMinutes:** `*int64` — SLA resolution time in minutes
    
</dd>
</dl>

<dl>
<dd>

**slaResponseMinutes:** `*int64` — SLA response time in minutes
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Automation.ListTriggers() -> *boltixgo.ListTriggersOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all automation triggers for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Automation.ListTriggers(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Automation.CreateTrigger(request) -> *boltixgo.AutomationTriggerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new automation trigger.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateTriggerInputBody{
        MatchType: boltixgo.CreateTriggerInputBodyMatchTypeExact,
        Name: "name",
    }
client.Automation.CreateTrigger(
        context.TODO(),
        request,
    )
}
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

**activeFrom:** `*time.Time` — When the trigger becomes active
    
</dd>
</dl>

<dl>
<dd>

**activeUntil:** `*time.Time` — When the trigger expires
    
</dd>
</dl>

<dl>
<dd>

**caseSensitive:** `*bool` — Whether keyword matching is case-sensitive
    
</dd>
</dl>

<dl>
<dd>

**channelName:** `*string` — Optional channel name scope
    
</dd>
</dl>

<dl>
<dd>

**conditions:** `*string` — Additional matching conditions
    
</dd>
</dl>

<dl>
<dd>

**enabled:** `*bool` — Whether the trigger is active
    
</dd>
</dl>

<dl>
<dd>

**keywords:** `any` — Keywords to match
    
</dd>
</dl>

<dl>
<dd>

**matchType:** `*boltixgo.CreateTriggerInputBodyMatchType` — How keywords are matched
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Trigger name
    
</dd>
</dl>

<dl>
<dd>

**priority:** `*int64` — Matching priority (lower number = higher priority)
    
</dd>
</dl>

<dl>
<dd>

**responseContent:** `any` — Response content payload
    
</dd>
</dl>

<dl>
<dd>

**responseType:** `*string` — Type of automated response
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Automation.GetTrigger(ID) -> *boltixgo.AutomationTriggerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single trigger by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetTriggerAutomationRequest{
        ID: "id",
    }
client.Automation.GetTrigger(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Trigger ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Automation.UpdateTrigger(ID, request) -> *boltixgo.AutomationTriggerResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing trigger.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateTriggerInputBody{
        ID: "id",
    }
client.Automation.UpdateTrigger(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Trigger ID
    
</dd>
</dl>

<dl>
<dd>

**activeFrom:** `*time.Time` — When the trigger becomes active
    
</dd>
</dl>

<dl>
<dd>

**activeUntil:** `*time.Time` — When the trigger expires
    
</dd>
</dl>

<dl>
<dd>

**caseSensitive:** `*bool` — Whether keyword matching is case-sensitive
    
</dd>
</dl>

<dl>
<dd>

**conditions:** `*string` — Additional matching conditions
    
</dd>
</dl>

<dl>
<dd>

**enabled:** `*bool` — Whether the trigger is active
    
</dd>
</dl>

<dl>
<dd>

**keywords:** `any` — Keywords to match
    
</dd>
</dl>

<dl>
<dd>

**matchType:** `*boltixgo.UpdateTriggerInputBodyMatchType` — How keywords are matched
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Trigger name
    
</dd>
</dl>

<dl>
<dd>

**priority:** `*int64` — Matching priority (lower number = higher priority)
    
</dd>
</dl>

<dl>
<dd>

**responseContent:** `any` — Response content payload
    
</dd>
</dl>

<dl>
<dd>

**responseType:** `*string` — Type of automated response
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Automation.DeleteTrigger(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes a trigger.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.DeleteTriggerAutomationRequest{
        ID: "id",
    }
client.Automation.DeleteTrigger(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Trigger ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Automation.ListWorkflows() -> *boltixgo.ListWorkflowsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all automation workflows for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Automation.ListWorkflows(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Automation.CreateWorkflow(request) -> *boltixgo.AutomationWorkflowResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new automation workflow.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateWorkflowInputBody{
        InitialMessageType: "initial_message_type",
        Name: "name",
    }
client.Automation.CreateWorkflow(
        context.TODO(),
        request,
    )
}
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

**cancelKeywords:** `any` — Keywords that cancel the workflow
    
</dd>
</dl>

<dl>
<dd>

**channelName:** `*string` — Optional channel name scope
    
</dd>
</dl>

<dl>
<dd>

**completionConfig:** `any` — Completion action configuration
    
</dd>
</dl>

<dl>
<dd>

**completionMessage:** `*string` — Message sent when workflow completes
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — Optional workflow description
    
</dd>
</dl>

<dl>
<dd>

**enabled:** `*bool` — Whether the workflow is active
    
</dd>
</dl>

<dl>
<dd>

**graph:** `any` — Workflow graph definition
    
</dd>
</dl>

<dl>
<dd>

**initialMessage:** `*string` — Initial message sent when workflow starts
    
</dd>
</dl>

<dl>
<dd>

**initialMessageType:** `string` — Type of the initial message
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Workflow name
    
</dd>
</dl>

<dl>
<dd>

**onCompleteAction:** `*string` — Action performed on completion
    
</dd>
</dl>

<dl>
<dd>

**panelConfig:** `any` — Panel UI configuration
    
</dd>
</dl>

<dl>
<dd>

**timeoutMessage:** `*string` — Message sent when workflow times out
    
</dd>
</dl>

<dl>
<dd>

**triggerButtonID:** `*string` — Button ID that triggers this workflow
    
</dd>
</dl>

<dl>
<dd>

**triggerKeywords:** `any` — Keywords that trigger this workflow
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Automation.GetWorkflow(ID) -> *boltixgo.AutomationWorkflowResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single workflow by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetWorkflowAutomationRequest{
        ID: "id",
    }
client.Automation.GetWorkflow(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Workflow ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Automation.UpdateWorkflow(ID, request) -> *boltixgo.AutomationWorkflowResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing workflow.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateWorkflowInputBody{
        ID: "id",
    }
client.Automation.UpdateWorkflow(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Workflow ID
    
</dd>
</dl>

<dl>
<dd>

**cancelKeywords:** `any` — Keywords that cancel the workflow
    
</dd>
</dl>

<dl>
<dd>

**completionConfig:** `any` — Completion action configuration
    
</dd>
</dl>

<dl>
<dd>

**completionMessage:** `*string` — Message sent when workflow completes
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — Optional workflow description
    
</dd>
</dl>

<dl>
<dd>

**enabled:** `*bool` — Whether the workflow is active
    
</dd>
</dl>

<dl>
<dd>

**graph:** `any` — Workflow graph definition
    
</dd>
</dl>

<dl>
<dd>

**initialMessage:** `*string` — Initial message sent when workflow starts
    
</dd>
</dl>

<dl>
<dd>

**initialMessageType:** `*string` — Type of the initial message
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Workflow name
    
</dd>
</dl>

<dl>
<dd>

**onCompleteAction:** `*string` — Action performed on completion
    
</dd>
</dl>

<dl>
<dd>

**panelConfig:** `any` — Panel UI configuration
    
</dd>
</dl>

<dl>
<dd>

**timeoutMessage:** `*string` — Message sent when workflow times out
    
</dd>
</dl>

<dl>
<dd>

**triggerButtonID:** `*string` — Button ID that triggers this workflow
    
</dd>
</dl>

<dl>
<dd>

**triggerKeywords:** `any` — Keywords that trigger this workflow
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Automation.DeleteWorkflow(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes a workflow.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.DeleteWorkflowAutomationRequest{
        ID: "id",
    }
client.Automation.DeleteWorkflow(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Workflow ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Campaigns
<details><summary><code>client.Campaigns.List() -> *boltixgo.ListCampaignsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all campaigns for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Campaigns.List(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Campaigns.Create(request) -> *boltixgo.CampaignResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new broadcast campaign.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateCampaignInputBody{
        Name: "name",
    }
client.Campaigns.Create(
        context.TODO(),
        request,
    )
}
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

**channelName:** `*string` — WhatsApp channel name
    
</dd>
</dl>

<dl>
<dd>

**headerMediaFilename:** `*string` — Header media filename
    
</dd>
</dl>

<dl>
<dd>

**headerMediaID:** `*string` — Header media ID
    
</dd>
</dl>

<dl>
<dd>

**headerMediaLocalPath:** `*string` — Header media local path
    
</dd>
</dl>

<dl>
<dd>

**headerMediaMimeType:** `*string` — Header media MIME type
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Campaign name
    
</dd>
</dl>

<dl>
<dd>

**scheduledAt:** `*time.Time` — Scheduled send time (nil = send immediately)
    
</dd>
</dl>

<dl>
<dd>

**templateID:** `*string` — Optional template ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Campaigns.Get(ID) -> *boltixgo.CampaignResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single campaign by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetCampaignsRequest{
        ID: "id",
    }
client.Campaigns.Get(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Campaign ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Campaigns.Update(ID, request) -> *boltixgo.CampaignResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing campaign (only allowed in draft status).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateCampaignInputBody{
        ID: "id",
    }
client.Campaigns.Update(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**channelName:** `*string` — WhatsApp channel name
    
</dd>
</dl>

<dl>
<dd>

**headerMediaFilename:** `*string` — Header media filename
    
</dd>
</dl>

<dl>
<dd>

**headerMediaID:** `*string` — Header media ID
    
</dd>
</dl>

<dl>
<dd>

**headerMediaLocalPath:** `*string` — Header media local path
    
</dd>
</dl>

<dl>
<dd>

**headerMediaMimeType:** `*string` — Header media MIME type
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Campaign name
    
</dd>
</dl>

<dl>
<dd>

**scheduledAt:** `*time.Time` — Scheduled send time
    
</dd>
</dl>

<dl>
<dd>

**templateID:** `*string` — Optional template ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Campaigns.Delete(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes a campaign.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.DeleteCampaignsRequest{
        ID: "id",
    }
client.Campaigns.Delete(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Campaign ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Campaigns.Cancel(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancels a campaign (cannot be restarted).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CancelCampaignsRequest{
        ID: "id",
    }
client.Campaigns.Cancel(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Campaign ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Campaigns.Pause(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Pauses a running campaign.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.PauseCampaignsRequest{
        ID: "id",
    }
client.Campaigns.Pause(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Campaign ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Campaigns.ListRecipients(ID) -> *boltixgo.ListRecipientsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all recipients for a campaign.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.ListRecipientsCampaignsRequest{
        ID: "id",
    }
client.Campaigns.ListRecipients(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Campaign ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Campaigns.AddRecipients(ID, request) -> *boltixgo.AddRecipientsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds recipients to a campaign.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.AddRecipientsInputBody{
        ID: "id",
    }
client.Campaigns.AddRecipients(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Campaign ID
    
</dd>
</dl>

<dl>
<dd>

**recipients:** `[]*boltixgo.RecipientInput` — List of recipients to add
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Campaigns.Start(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Starts sending a draft campaign.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.StartCampaignsRequest{
        ID: "id",
    }
client.Campaigns.Start(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Campaign ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Channels
<details><summary><code>client.Channels.List() -> *boltixgo.ListChannelsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all WhatsApp channels for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Channels.List(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.Create(request) -> *boltixgo.ChannelResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new WhatsApp channel.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateChannelInputBody{
        Name: "name",
    }
client.Channels.Create(
        context.TODO(),
        request,
    )
}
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

**apiVersion:** `*string` — Meta API version (e.g. v21.0)
    
</dd>
</dl>

<dl>
<dd>

**appID:** `*string` — Meta App ID
    
</dd>
</dl>

<dl>
<dd>

**autoRead:** `*bool` — Whether incoming messages are automatically marked as read
    
</dd>
</dl>

<dl>
<dd>

**businessID:** `*string` — Meta Business ID
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Channel name (unique within organization)
    
</dd>
</dl>

<dl>
<dd>

**phoneID:** `*string` — Meta phone number ID
    
</dd>
</dl>

<dl>
<dd>

**primaryInbound:** `*bool` — Whether this is the primary inbound channel
    
</dd>
</dl>

<dl>
<dd>

**primaryOutbound:** `*bool` — Whether this is the primary outbound channel
    
</dd>
</dl>

<dl>
<dd>

**token:** `*string` — Meta access token (stored encrypted)
    
</dd>
</dl>

<dl>
<dd>

**verifyToken:** `*string` — Webhook verify token
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.Get(ID) -> *boltixgo.ChannelResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single channel by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetChannelsRequest{
        ID: "id",
    }
client.Channels.Get(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Channel ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.Update(ID, request) -> *boltixgo.ChannelResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing channel.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateChannelInputBody{
        ID: "id",
    }
client.Channels.Update(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Channel ID
    
</dd>
</dl>

<dl>
<dd>

**apiVersion:** `*string` — Meta API version
    
</dd>
</dl>

<dl>
<dd>

**autoRead:** `*bool` — Whether incoming messages are automatically marked as read
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Channel name
    
</dd>
</dl>

<dl>
<dd>

**primaryInbound:** `*bool` — Whether this is the primary inbound channel
    
</dd>
</dl>

<dl>
<dd>

**primaryOutbound:** `*bool` — Whether this is the primary outbound channel
    
</dd>
</dl>

<dl>
<dd>

**status:** `*boltixgo.UpdateChannelInputBodyStatus` — Channel operational status
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Channels.Delete(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes a channel.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.DeleteChannelsRequest{
        ID: "id",
    }
client.Channels.Delete(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Channel ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Contacts
<details><summary><code>client.Contacts.List() -> *boltixgo.ListContactsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all contacts for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Contacts.List(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Contacts.Create(request) -> *boltixgo.ContactResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates or retrieves an existing contact by channel and phone number.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateContactInputBody{
        ChannelName: "channel_name",
        PhoneNumber: "phone_number",
    }
client.Contacts.Create(
        context.TODO(),
        request,
    )
}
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

**assignedTo:** `*string` — Account to assign the contact to
    
</dd>
</dl>

<dl>
<dd>

**channelName:** `string` — Channel the contact belongs to
    
</dd>
</dl>

<dl>
<dd>

**displayName:** `*string` — Optional display name
    
</dd>
</dl>

<dl>
<dd>

**metadata:** `any` — Arbitrary metadata
    
</dd>
</dl>

<dl>
<dd>

**phoneNumber:** `string` — Contact phone number
    
</dd>
</dl>

<dl>
<dd>

**tags:** `any` — Tags to attach to the contact
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Contacts.Get(ID) -> *boltixgo.ContactResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single contact by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetContactsRequest{
        ID: "id",
    }
client.Contacts.Get(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Contact ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Contacts.Update(ID, request) -> *boltixgo.ContactResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing contact.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateContactInputBody{
        ID: "id",
    }
client.Contacts.Update(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Contact ID
    
</dd>
</dl>

<dl>
<dd>

**displayName:** `*string` — Contact display name
    
</dd>
</dl>

<dl>
<dd>

**marketingOptout:** `*bool` — Whether the contact has opted out of marketing
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Contacts.Delete(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes a contact.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.DeleteContactsRequest{
        ID: "id",
    }
client.Contacts.Delete(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Contact ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Contacts.Assign(ID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Assigns a contact to an account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.AssignInputBody{
        ID: "id",
    }
client.Contacts.Assign(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Contact ID
    
</dd>
</dl>

<dl>
<dd>

**accountID:** `*string` — Account to assign to; omit or set null to unassign
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Contacts.MarkRead(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks a contact's conversation as read.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.MarkReadContactsRequest{
        ID: "id",
    }
client.Contacts.MarkRead(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Contact ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Contacts.SetTags(ID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Replaces all tags on a contact.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.SetTagsInputBody{
        ID: "id",
        Tags: map[string]any{
            "key": "value",
        },
    }
client.Contacts.SetTags(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Contact ID
    
</dd>
</dl>

<dl>
<dd>

**tags:** `any` 
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Messages
<details><summary><code>client.Messages.List(ID) -> *boltixgo.ListMessagesOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns messages for a contact with pagination.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.ListMessagesRequest{
        ID: "id",
    }
client.Messages.List(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Contact ID
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int64` — Maximum number of messages to return (default 50, max 200)
    
</dd>
</dl>

<dl>
<dd>

**offset:** `*int64` — Number of messages to skip
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Messages.Send(ID, request) -> *boltixgo.MessageResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Sends a message to a contact.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.SendMessageInputBody{
        ID: "id",
        Kind: "kind",
    }
client.Messages.Send(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Contact ID
    
</dd>
</dl>

<dl>
<dd>

**body:** `*string` — Message text body
    
</dd>
</dl>

<dl>
<dd>

**interactive:** `any` — Interactive message payload
    
</dd>
</dl>

<dl>
<dd>

**kind:** `string` — Message kind (text, image, video, audio, document, template, interactive, reaction, location)
    
</dd>
</dl>

<dl>
<dd>

**mediaName:** `*string` — File name of attached media
    
</dd>
</dl>

<dl>
<dd>

**mediaType:** `*string` — MIME type of attached media
    
</dd>
</dl>

<dl>
<dd>

**mediaURL:** `*string` — URL of attached media
    
</dd>
</dl>

<dl>
<dd>

**replyTo:** `*string` — External ID of the message being replied to
    
</dd>
</dl>

<dl>
<dd>

**templateName:** `*string` — Template name for template messages
    
</dd>
</dl>

<dl>
<dd>

**templateParams:** `any` — Template parameters
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Audit
<details><summary><code>client.Audit.ListEvents() -> *boltixgo.ListEventsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns audit events for the current organization with optional filters.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.ListEventsAuditRequest{}
client.Audit.ListEvents(
        context.TODO(),
        request,
    )
}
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

**resourceType:** `*string` — Filter by resource type
    
</dd>
</dl>

<dl>
<dd>

**resourceID:** `*string` — Filter by resource ID (UUID)
    
</dd>
</dl>

<dl>
<dd>

**accountID:** `*string` — Filter by account ID (UUID)
    
</dd>
</dl>

<dl>
<dd>

**action:** `*string` — Filter by action
    
</dd>
</dl>

<dl>
<dd>

**limit:** `*int64` — Maximum number of results to return
    
</dd>
</dl>

<dl>
<dd>

**offset:** `*int64` — Number of results to skip
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Audit.GetEvent(ID) -> *boltixgo.EventResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single audit event by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetEventAuditRequest{
        ID: "id",
    }
client.Audit.GetEvent(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Event ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Insights
<details><summary><code>client.Insights.ListPanels() -> *boltixgo.ListPanelsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all analytics panels for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Insights.ListPanels(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Insights.CreatePanel(request) -> *boltixgo.PanelResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new analytics panel.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreatePanelInputBody{
        DataSource: boltixgo.CreatePanelInputBodyDataSourceMessages,
        Metric: boltixgo.CreatePanelInputBodyMetricCount,
        Name: "name",
    }
client.Insights.CreatePanel(
        context.TODO(),
        request,
    )
}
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

**chartType:** `*string` — Chart type (line, bar, pie) — required when display_type is chart
    
</dd>
</dl>

<dl>
<dd>

**color:** `*string` — Display color
    
</dd>
</dl>

<dl>
<dd>

**config:** `any` — Additional JSON configuration
    
</dd>
</dl>

<dl>
<dd>

**dataSource:** `*boltixgo.CreatePanelInputBodyDataSource` — Data source
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — Optional description
    
</dd>
</dl>

<dl>
<dd>

**displayOrder:** `*int64` — Display ordering index
    
</dd>
</dl>

<dl>
<dd>

**displayType:** `*boltixgo.CreatePanelInputBodyDisplayType` — Display type (defaults to number)
    
</dd>
</dl>

<dl>
<dd>

**field:** `*string` — Field for sum/avg metrics
    
</dd>
</dl>

<dl>
<dd>

**filters:** `[]*boltixgo.PanelFilterInput` — Filter conditions
    
</dd>
</dl>

<dl>
<dd>

**gridH:** `*int64` — Grid height
    
</dd>
</dl>

<dl>
<dd>

**gridW:** `*int64` — Grid width
    
</dd>
</dl>

<dl>
<dd>

**gridX:** `*int64` — Grid X position
    
</dd>
</dl>

<dl>
<dd>

**gridY:** `*int64` — Grid Y position
    
</dd>
</dl>

<dl>
<dd>

**groupByField:** `*string` — Field to group results by
    
</dd>
</dl>

<dl>
<dd>

**isShared:** `*bool` — Whether the panel is shared across accounts
    
</dd>
</dl>

<dl>
<dd>

**metric:** `*boltixgo.CreatePanelInputBodyMetric` — Aggregation metric
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Panel name
    
</dd>
</dl>

<dl>
<dd>

**showChange:** `*bool` — Whether to show change vs previous period
    
</dd>
</dl>

<dl>
<dd>

**size:** `*boltixgo.CreatePanelInputBodySize` — Panel size (defaults to medium)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Insights.GetPanel(ID) -> *boltixgo.PanelResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single panel by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetPanelInsightsRequest{
        ID: "id",
    }
client.Insights.GetPanel(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Panel ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Insights.UpdatePanel(ID, request) -> *boltixgo.PanelResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing panel.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdatePanelInputBody{
        ID: "id",
    }
client.Insights.UpdatePanel(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Panel ID
    
</dd>
</dl>

<dl>
<dd>

**chartType:** `*string` — Chart type (line, bar, pie)
    
</dd>
</dl>

<dl>
<dd>

**color:** `*string` — Display color
    
</dd>
</dl>

<dl>
<dd>

**config:** `any` — Additional JSON configuration
    
</dd>
</dl>

<dl>
<dd>

**dataSource:** `*boltixgo.UpdatePanelInputBodyDataSource` — Data source
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — Optional description
    
</dd>
</dl>

<dl>
<dd>

**displayOrder:** `*int64` — Display ordering index
    
</dd>
</dl>

<dl>
<dd>

**displayType:** `*boltixgo.UpdatePanelInputBodyDisplayType` — Display type
    
</dd>
</dl>

<dl>
<dd>

**field:** `*string` — Field for sum/avg metrics
    
</dd>
</dl>

<dl>
<dd>

**filters:** `[]*boltixgo.PanelFilterInput` — Filter conditions (replaces existing filters)
    
</dd>
</dl>

<dl>
<dd>

**gridH:** `*int64` — Grid height
    
</dd>
</dl>

<dl>
<dd>

**gridW:** `*int64` — Grid width
    
</dd>
</dl>

<dl>
<dd>

**gridX:** `*int64` — Grid X position
    
</dd>
</dl>

<dl>
<dd>

**gridY:** `*int64` — Grid Y position
    
</dd>
</dl>

<dl>
<dd>

**groupByField:** `*string` — Field to group results by
    
</dd>
</dl>

<dl>
<dd>

**isDefault:** `*bool` — Whether this is a default panel
    
</dd>
</dl>

<dl>
<dd>

**isShared:** `*bool` — Whether the panel is shared across accounts
    
</dd>
</dl>

<dl>
<dd>

**metric:** `*boltixgo.UpdatePanelInputBodyMetric` — Aggregation metric
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Panel name
    
</dd>
</dl>

<dl>
<dd>

**showChange:** `*bool` — Whether to show change vs previous period
    
</dd>
</dl>

<dl>
<dd>

**size:** `*boltixgo.UpdatePanelInputBodySize` — Panel size
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Insights.DeletePanel(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes a panel.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.DeletePanelInsightsRequest{
        ID: "id",
    }
client.Insights.DeletePanel(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Panel ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Insights.GetPanelData(ID) -> *boltixgo.PanelDataResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the computed data for a panel.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetPanelDataInsightsRequest{
        ID: "id",
    }
client.Insights.GetPanelData(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Panel ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Intelligence
<details><summary><code>client.Intelligence.ListContexts() -> *boltixgo.ListContextsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all AI contexts for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Intelligence.ListContexts(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Intelligence.CreateContext(request) -> *boltixgo.IntelligenceContextResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new AI context.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateContextInputBody{
        ContextType: boltixgo.CreateContextInputBodyContextTypeStatic,
        Name: "name",
    }
client.Intelligence.CreateContext(
        context.TODO(),
        request,
    )
}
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

**apiConfig:** `any` — API configuration (for api type)
    
</dd>
</dl>

<dl>
<dd>

**channelName:** `*string` — Optional channel this context is scoped to
    
</dd>
</dl>

<dl>
<dd>

**contextType:** `*boltixgo.CreateContextInputBodyContextType` — Type of context source
    
</dd>
</dl>

<dl>
<dd>

**isEnabled:** `*bool` — Whether this context is active (defaults to true)
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Context name
    
</dd>
</dl>

<dl>
<dd>

**priority:** `*int64` — Priority order for context selection (defaults to 0)
    
</dd>
</dl>

<dl>
<dd>

**staticContent:** `*string` — Static text content (for static type)
    
</dd>
</dl>

<dl>
<dd>

**triggerKeywords:** `[]string` — Keywords that trigger this context
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Intelligence.GetContext(ID) -> *boltixgo.IntelligenceContextResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single AI context by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetContextIntelligenceRequest{
        ID: "id",
    }
client.Intelligence.GetContext(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Context ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Intelligence.UpdateContext(ID, request) -> *boltixgo.IntelligenceContextResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing AI context.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateContextInputBody{
        ID: "id",
    }
client.Intelligence.UpdateContext(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Context ID
    
</dd>
</dl>

<dl>
<dd>

**apiConfig:** `any` — API configuration (for api type)
    
</dd>
</dl>

<dl>
<dd>

**channelName:** `*string` — Optional channel this context is scoped to
    
</dd>
</dl>

<dl>
<dd>

**contextType:** `*boltixgo.UpdateContextInputBodyContextType` — Type of context source
    
</dd>
</dl>

<dl>
<dd>

**isEnabled:** `*bool` — Whether this context is active
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Context name
    
</dd>
</dl>

<dl>
<dd>

**priority:** `*int64` — Priority order for context selection
    
</dd>
</dl>

<dl>
<dd>

**staticContent:** `*string` — Static text content (for static type)
    
</dd>
</dl>

<dl>
<dd>

**triggerKeywords:** `[]string` — Keywords that trigger this context
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Intelligence.DeleteContext(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes an AI context.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.DeleteContextIntelligenceRequest{
        ID: "id",
    }
client.Intelligence.DeleteContext(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Context ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Media
<details><summary><code>client.Media.CreateDownloadURL(request) -> *boltixgo.CreateDownloadURLOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a presigned URL the client can download media from directly. The key must belong to the caller's organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateDownloadURLInputBody{
        Key: "key",
    }
client.Media.CreateDownloadURL(
        context.TODO(),
        request,
    )
}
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

**key:** `string` — Storage key of the media to download (as stored on a message)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Media.CreateUploadURL(request) -> *boltixgo.CreateUploadURLOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a presigned URL the client can upload a file to directly, plus the storage key to reference when sending the message.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateUploadURLInputBody{
        ContentType: "content_type",
        FileName: "file_name",
    }
client.Media.CreateUploadURL(
        context.TODO(),
        request,
    )
}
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

**contentType:** `string` — MIME type the client will upload with
    
</dd>
</dl>

<dl>
<dd>

**fileName:** `string` — Original file name; used as the final path segment of the storage key
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Organizations
<details><summary><code>client.Organizations.GetCurrent() -> *boltixgo.OrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the organization from the authenticated user's token.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organizations.GetCurrent(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.List() -> *boltixgo.ListOrganizationsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all organizations the authenticated user has access to.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Organizations.List(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Organizations.Create(request) -> *boltixgo.OrganizationResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateOrganizationInputBody{
        Name: "name",
        Slug: "slug",
    }
client.Organizations.Create(
        context.TODO(),
        request,
    )
}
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

**config:** `any` — Organization configuration (arbitrary JSON)
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Organization name
    
</dd>
</dl>

<dl>
<dd>

**slug:** `string` — Organization slug (lowercase alphanumeric with hyphens)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Routing
<details><summary><code>client.Routing.ListHandoffs() -> *boltixgo.ListHandoffsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all handoffs for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.ListHandoffsRoutingRequest{}
client.Routing.ListHandoffs(
        context.TODO(),
        request,
    )
}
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

**status:** `*string` — Filter by handoff status (optional)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Routing.CreateHandoff(request) -> *boltixgo.HandoffResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new conversation handoff to a human agent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateHandoffInputBody{
        ChannelName: "channel_name",
        ContactID: "contact_id",
        PhoneNumber: "phone_number",
    }
client.Routing.CreateHandoff(
        context.TODO(),
        request,
    )
}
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

**channelName:** `string` — Channel name
    
</dd>
</dl>

<dl>
<dd>

**contactID:** `string` — Contact associated with the handoff
    
</dd>
</dl>

<dl>
<dd>

**notes:** `*string` — Optional notes
    
</dd>
</dl>

<dl>
<dd>

**phoneNumber:** `string` — Phone number
    
</dd>
</dl>

<dl>
<dd>

**source:** `*boltixgo.CreateHandoffInputBodySource` — Handoff source (defaults to manual)
    
</dd>
</dl>

<dl>
<dd>

**teamID:** `*string` — Optional team to assign the handoff to
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Routing.PickNextHandoff(request) -> *boltixgo.HandoffResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Picks the next available handoff from the queue.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.PickNextHandoffInputBody{
        TeamID: "team_id",
    }
client.Routing.PickNextHandoff(
        context.TODO(),
        request,
    )
}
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

**teamID:** `string` — Team to pick the next handoff from
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Routing.AssignHandoff(ID, request) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Assigns a handoff to a specific agent.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.AssignHandoffInputBody{
        ID: "id",
        AgentID: "agent_id",
    }
client.Routing.AssignHandoff(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Handoff ID
    
</dd>
</dl>

<dl>
<dd>

**agentID:** `string` — Agent to assign the handoff to
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Routing.ResumeHandoff(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resumes automation for a handoff (returns conversation to bot).
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.ResumeHandoffRoutingRequest{
        ID: "id",
    }
client.Routing.ResumeHandoff(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Handoff ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Routing.ListTeams() -> *boltixgo.ListTeamsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all teams for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Routing.ListTeams(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Routing.CreateTeam(request) -> *boltixgo.TeamResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new agent team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateTeamInputBody{
        Name: "name",
    }
client.Routing.CreateTeam(
        context.TODO(),
        request,
    )
}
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

**active:** `*bool` — Whether the team is active (defaults to true)
    
</dd>
</dl>

<dl>
<dd>

**assignmentStrategy:** `*boltixgo.CreateTeamInputBodyAssignmentStrategy` — Assignment strategy (defaults to round_robin)
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — Optional team description
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Team name
    
</dd>
</dl>

<dl>
<dd>

**perAgentTimeoutSecs:** `*int64` — Per-agent timeout in seconds
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Routing.GetTeam(ID) -> *boltixgo.TeamResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single team by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetTeamRoutingRequest{
        ID: "id",
    }
client.Routing.GetTeam(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Team ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Routing.UpdateTeam(ID, request) -> *boltixgo.TeamResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateTeamInputBody{
        ID: "id",
    }
client.Routing.UpdateTeam(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Team ID
    
</dd>
</dl>

<dl>
<dd>

**active:** `*bool` — Whether the team is active
    
</dd>
</dl>

<dl>
<dd>

**assignmentStrategy:** `*boltixgo.UpdateTeamInputBodyAssignmentStrategy` — Assignment strategy
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — Optional team description
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Team name
    
</dd>
</dl>

<dl>
<dd>

**perAgentTimeoutSecs:** `*int64` — Per-agent timeout in seconds
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Routing.DeleteTeam(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes a team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.DeleteTeamRoutingRequest{
        ID: "id",
    }
client.Routing.DeleteTeam(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Team ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Routing.ListAgents(ID) -> *boltixgo.ListAgentsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all agents in a team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.ListAgentsRoutingRequest{
        ID: "id",
    }
client.Routing.ListAgents(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Team ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Routing.AddAgent(ID, request) -> *boltixgo.AgentResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds an account as an agent to a team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.AddAgentInputBody{
        ID: "id",
        AccountID: "account_id",
    }
client.Routing.AddAgent(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Team ID
    
</dd>
</dl>

<dl>
<dd>

**accountID:** `string` — Account to add as agent
    
</dd>
</dl>

<dl>
<dd>

**role:** `*boltixgo.AddAgentInputBodyRole` — Agent role (defaults to agent)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Routing.RemoveAgent(ID, AgentID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Removes an agent from a team.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.RemoveAgentRoutingRequest{
        ID: "id",
        AgentID: "agent_id",
    }
client.Routing.RemoveAgent(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Team ID
    
</dd>
</dl>

<dl>
<dd>

**agentID:** `string` — Account ID of the agent to remove
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Snippets
<details><summary><code>client.Snippets.List() -> *boltixgo.ListSnippetsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all snippets for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Snippets.List(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Snippets.Create(request) -> *boltixgo.SnippetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new text snippet.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateSnippetInputBody{
        Content: "content",
        Name: "name",
    }
client.Snippets.Create(
        context.TODO(),
        request,
    )
}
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

**buttons:** `any` — Optional action buttons attached to the snippet
    
</dd>
</dl>

<dl>
<dd>

**category:** `*string` — Optional category label
    
</dd>
</dl>

<dl>
<dd>

**content:** `string` — Snippet text content
    
</dd>
</dl>

<dl>
<dd>

**isActive:** `*bool` — Whether the snippet is active (defaults to true)
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Snippet name
    
</dd>
</dl>

<dl>
<dd>

**shortcut:** `*string` — Optional keyboard shortcut
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Snippets.Get(ID) -> *boltixgo.SnippetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single snippet by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetSnippetsRequest{
        ID: "id",
    }
client.Snippets.Get(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Snippet ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Snippets.Update(ID, request) -> *boltixgo.SnippetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing snippet.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateSnippetInputBody{
        ID: "id",
    }
client.Snippets.Update(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Snippet ID
    
</dd>
</dl>

<dl>
<dd>

**buttons:** `any` — Optional action buttons attached to the snippet
    
</dd>
</dl>

<dl>
<dd>

**category:** `*string` — Optional category label
    
</dd>
</dl>

<dl>
<dd>

**content:** `*string` — Snippet text content
    
</dd>
</dl>

<dl>
<dd>

**isActive:** `*bool` — Whether the snippet is active
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Snippet name
    
</dd>
</dl>

<dl>
<dd>

**shortcut:** `*string` — Optional keyboard shortcut
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Snippets.Delete(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes a snippet.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.DeleteSnippetsRequest{
        ID: "id",
    }
client.Snippets.Delete(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Snippet ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Catalog
<details><summary><code>client.Catalog.ListStores() -> *boltixgo.ListStoresOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all catalog stores for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Catalog.ListStores(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Catalog.CreateStore(request) -> *boltixgo.StoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new catalog store.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateStoreInputBody{
        Name: "name",
    }
client.Catalog.CreateStore(
        context.TODO(),
        request,
    )
}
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

**channelName:** `*string` — Optional channel name
    
</dd>
</dl>

<dl>
<dd>

**isActive:** `*bool` — Whether the store is active (defaults to true)
    
</dd>
</dl>

<dl>
<dd>

**metaCatalogID:** `*string` — Optional Meta catalog ID
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Store name
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Catalog.GetStore(ID) -> *boltixgo.StoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single store by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetStoreCatalogRequest{
        ID: "id",
    }
client.Catalog.GetStore(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Store ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Catalog.UpdateStore(ID, request) -> *boltixgo.StoreResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing store.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateStoreInputBody{
        ID: "id",
    }
client.Catalog.UpdateStore(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Store ID
    
</dd>
</dl>

<dl>
<dd>

**channelName:** `*string` — Optional channel name
    
</dd>
</dl>

<dl>
<dd>

**isActive:** `*bool` — Whether the store is active
    
</dd>
</dl>

<dl>
<dd>

**metaCatalogID:** `*string` — Optional Meta catalog ID
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Store name
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Catalog.DeleteStore(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes a store.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.DeleteStoreCatalogRequest{
        ID: "id",
    }
client.Catalog.DeleteStore(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Store ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Catalog.ListProducts(ID) -> *boltixgo.ListProductsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all products in a store.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.ListProductsCatalogRequest{
        ID: "id",
    }
client.Catalog.ListProducts(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Store ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Catalog.CreateProduct(ID, request) -> *boltixgo.ProductResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new product in a store.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateProductInputBody{
        ID: "id",
        Name: "name",
        Price: int64(1000000),
    }
client.Catalog.CreateProduct(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Store ID
    
</dd>
</dl>

<dl>
<dd>

**currency:** `*string` — Currency code (defaults to USD)
    
</dd>
</dl>

<dl>
<dd>

**description:** `*string` — Optional product description
    
</dd>
</dl>

<dl>
<dd>

**imageURL:** `*string` — Optional product image URL
    
</dd>
</dl>

<dl>
<dd>

**isActive:** `*bool` — Whether the product is active (defaults to true)
    
</dd>
</dl>

<dl>
<dd>

**metaProductID:** `*string` — Optional Meta product ID
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Product name
    
</dd>
</dl>

<dl>
<dd>

**price:** `int64` — Price in cents (e.g. 1999 = $19.99)
    
</dd>
</dl>

<dl>
<dd>

**retailerID:** `*string` — Optional retailer ID
    
</dd>
</dl>

<dl>
<dd>

**url:** `*string` — Optional product URL
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Tags
<details><summary><code>client.Tags.List() -> *boltixgo.ListTagsOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all tags for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Tags.List(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Tags.Create(request) -> *boltixgo.TagResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new tag in the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateTagInputBody{
        Name: "name",
    }
client.Tags.Create(
        context.TODO(),
        request,
    )
}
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

**color:** `*boltixgo.CreateTagInputBodyColor` — Tag color (defaults to gray if not specified)
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Tag name (unique within organization)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Tags.Update(Name, request) -> *boltixgo.TagResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates a tag's color.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateTagInputBody{
        Name: "name",
    }
client.Tags.Update(
        context.TODO(),
        request,
    )
}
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

**name:** `string` — Tag name
    
</dd>
</dl>

<dl>
<dd>

**color:** `*boltixgo.UpdateTagInputBodyColor` — Tag color
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Tags.Delete(Name) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes a tag.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.DeleteTagsRequest{
        Name: "name",
    }
client.Tags.Delete(
        context.TODO(),
        request,
    )
}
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

**name:** `string` — Tag name
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Templates
<details><summary><code>client.Templates.List() -> *boltixgo.ListTemplatesOutputBody</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all WhatsApp message templates for the current organization.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Templates.List(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Templates.Create(request) -> *boltixgo.TemplateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new WhatsApp message template.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.CreateTemplateInputBody{
        BodyContent: "body_content",
        Language: "language",
        Name: "name",
    }
client.Templates.Create(
        context.TODO(),
        request,
    )
}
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

**addSecurityRecommendation:** `*bool` — Whether to add a security recommendation
    
</dd>
</dl>

<dl>
<dd>

**bodyContent:** `string` — Template body text
    
</dd>
</dl>

<dl>
<dd>

**buttons:** `any` — Action buttons attached to the template
    
</dd>
</dl>

<dl>
<dd>

**category:** `*string` — Template category
    
</dd>
</dl>

<dl>
<dd>

**channelName:** `*string` — WhatsApp channel name
    
</dd>
</dl>

<dl>
<dd>

**codeExpirationMinutes:** `*int64` — OTP code expiration in minutes
    
</dd>
</dl>

<dl>
<dd>

**displayName:** `*string` — Human-readable display name
    
</dd>
</dl>

<dl>
<dd>

**footerContent:** `*string` — Footer text
    
</dd>
</dl>

<dl>
<dd>

**headerContent:** `*string` — Header content
    
</dd>
</dl>

<dl>
<dd>

**headerType:** `*string` — Header type (TEXT, IMAGE, VIDEO, DOCUMENT)
    
</dd>
</dl>

<dl>
<dd>

**language:** `string` — Template language code (e.g., en_US)
    
</dd>
</dl>

<dl>
<dd>

**metaTemplateID:** `*string` — Meta (Facebook) template ID
    
</dd>
</dl>

<dl>
<dd>

**name:** `string` — Template name
    
</dd>
</dl>

<dl>
<dd>

**qualityRating:** `*string` — Template quality rating (defaults to UNKNOWN)
    
</dd>
</dl>

<dl>
<dd>

**sampleValues:** `any` — Sample variable values for the template
    
</dd>
</dl>

<dl>
<dd>

**status:** `*string` — Template approval status (defaults to PENDING)
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Templates.Sync() -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Synchronizes templates with Meta's template library.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
client.Templates.Sync(
        context.TODO(),
    )
}
```
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Templates.Get(ID) -> *boltixgo.TemplateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a single template by ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.GetTemplatesRequest{
        ID: "id",
    }
client.Templates.Get(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Template ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Templates.Update(ID, request) -> *boltixgo.TemplateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing template.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.UpdateTemplateInputBody{
        ID: "id",
    }
client.Templates.Update(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Template ID
    
</dd>
</dl>

<dl>
<dd>

**addSecurityRecommendation:** `*bool` — Whether to add a security recommendation
    
</dd>
</dl>

<dl>
<dd>

**bodyContent:** `*string` — Template body text
    
</dd>
</dl>

<dl>
<dd>

**buttons:** `any` — Action buttons attached to the template
    
</dd>
</dl>

<dl>
<dd>

**category:** `*string` — Template category
    
</dd>
</dl>

<dl>
<dd>

**channelName:** `*string` — WhatsApp channel name
    
</dd>
</dl>

<dl>
<dd>

**codeExpirationMinutes:** `*int64` — OTP code expiration in minutes
    
</dd>
</dl>

<dl>
<dd>

**displayName:** `*string` — Human-readable display name
    
</dd>
</dl>

<dl>
<dd>

**footerContent:** `*string` — Footer text
    
</dd>
</dl>

<dl>
<dd>

**headerContent:** `*string` — Header content
    
</dd>
</dl>

<dl>
<dd>

**headerType:** `*string` — Header type (TEXT, IMAGE, VIDEO, DOCUMENT)
    
</dd>
</dl>

<dl>
<dd>

**language:** `*string` — Template language code (e.g., en_US)
    
</dd>
</dl>

<dl>
<dd>

**metaTemplateID:** `*string` — Meta (Facebook) template ID
    
</dd>
</dl>

<dl>
<dd>

**name:** `*string` — Template name
    
</dd>
</dl>

<dl>
<dd>

**qualityRating:** `*string` — Template quality rating
    
</dd>
</dl>

<dl>
<dd>

**sampleValues:** `any` — Sample variable values for the template
    
</dd>
</dl>

<dl>
<dd>

**status:** `*string` — Template approval status
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Templates.Delete(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Soft-deletes a template.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.DeleteTemplatesRequest{
        ID: "id",
    }
client.Templates.Delete(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Template ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.Templates.Submit(ID) -> error</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Submits a template to Meta for approval.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```go
request := &boltixgo.SubmitTemplatesRequest{
        ID: "id",
    }
client.Templates.Submit(
        context.TODO(),
        request,
    )
}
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

**id:** `string` — Template ID
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

