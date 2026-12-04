# Delete an identity provider

Delete an identity provider (IdP) when it is no longer needed for sign-in. Deletion takes effect immediately, so users who rely on the IdP can no longer use it for single sign-on (SSO).

## Before you begin

- Remove the IdP’s group mappings.
- Unlink the IdP from any external organizations.
- If you also plan to remove the associated domain, delete the IdP first.

## Deletion process

Follow the steps in order. Expand a step to view its instructions.

<details>
<summary><strong>1. Clear active dependencies</strong></summary>

In Security Cloud Control, go to **Platform Administration → Identity Providers**. Open the IdP’s options, remove its group mappings, and unlink it from any external organizations. The IdP must have no active dependencies before you can delete it.

</details>

<details>
<summary><strong>2. Review and confirm deletion</strong></summary>

Open the IdP’s options and select **Delete**. Review the confirmation message, select the acknowledgment checkbox, and select **Delete** to confirm.

Deletion cannot be undone and immediately stops SSO sign-in through this IdP. If you also plan to remove the associated domain, delete the IdP before removing the domain.

</details>

<details>
<summary><strong>3. Help affected users sign in</strong></summary>

Users who signed in through the deleted IdP can select **Forgot password?** on the Cisco Security Cloud sign-in page to reset their passwords before signing in again. They may also need to set up multifactor authentication (MFA) again.

</details>
