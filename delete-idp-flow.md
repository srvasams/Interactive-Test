# Delete an Identity Provider

Use the expandable process steps below to remove an identity provider (IdP) and prepare affected users for their next sign-in.

[Open the updated HTML flow](delete-idp-flow.html)

## Process steps

<details>
<summary><strong>1. Clear active dependencies</strong></summary>

Go to **Platform Administration → Identity Providers**. Remove the IdP’s group mappings and unlink it from external organizations before deletion.

</details>

<details>
<summary><strong>2. Review and confirm IdP deletion</strong></summary>

Open the IdP’s more options menu and choose **Delete**. Review the warning, select the acknowledgment, and confirm. Deletion immediately affects sign-ins for users who rely on the IdP.

**Associated domain:** Delete the IdP before removing its associated domain.

</details>

<details>
<summary><strong>3. Help affected users sign in</strong></summary>

At their next login, users in the affected email domain can choose **Forgot password?** and reset their password. They may also need to set up MFA.

</details>
