## Troubleshooting

Each problem below says what you see, why it happens and what to do. If none of them fits, see [Support](/support.html).

## Before you start

Find the problem that matches what you see. Each one links to the guide it belongs to.

## 1. The verification email has not come, or its link has expired

What you see: no email from Nexsus, or a link that no longer opens. Why: the link works for 24 hours and can be used once.

1. Look in your spam or junk folder for the email from Nexsus.
2. On the [sign-in page](https://dash.nexsus.com.au/login), find **Just signed up? Verify your email first** and press **resend the link**.
3. Open the newest email and press **Verify email**.

## 2. Sign-in is refused just after sign-up

What you see: **Incorrect email or password, or your account isn’t active.** Why: your workspace may still be being built. How long that takes, as the sign-up page says: Sign up with your email; your workspace is ready about a minute and a half after you click the verification link.

1. Wait until the sign-up page has changed from **Setting up your workspace…** to **Your workspace is ready.**
2. Type your **Email** and **Password** again, exactly as you chose them, and press **Sign in**.
3. If it is still refused, wait a while before trying again: after repeated wrong attempts an account is locked for a short time ([Security page](/security.html#passwords)).

## 3. Your authenticator app is lost

What you see: the sign-in page asks for a code you cannot make. Why: two-factor sign-in is on, so the sign-in asks for a code from your authenticator app.

1. At the code step, type one of your backup codes. The page says **Lost your device? Use one of your one-time backup codes.**
2. Once you are in, open **Security**. It still says **Two-factor authentication is ON.**
3. In the box under that line, type your current password and press **Disable two-factor**.
4. Press **Enable two-factor** and set it up with your new phone, as steps 2 to 4 of [Security](/docs/nexsus-dashboard-overview/3e-nexsus-security-two-factor-sign-in-log.html) say. Save the new backup codes it shows.
5. If no backup code is left, write to us. For help with Nexsus, email hello@nexsus.com.au.

## 4. Your assistant will not connect, or asks you to sign in again

What you see: your assistant says it cannot reach Nexsus, or opens the Nexsus sign-in page again. Why: the sign-in your assistant holds may have run out. How long it lasts is on the [Security page](/security.html#connections).

1. Check the address is exactly https://app.nexsus.com.au/mcp, ending in /mcp.
2. Remove Nexsus from your assistant and add it again, following [Connect Nexsus to Claude](/docs/nexsus-getting-started/1a-connect-nexsus-to-claude.html), [Connect Nexsus to ChatGPT](/docs/nexsus-getting-started/1b-connect-nexsus-to-chatgpt.html) or [Connect another assistant](/docs/nexsus-getting-started/1c-connect-another-assistant.html).
3. When **Authorize access** opens, sign in again.

## 5. The MCP address, opened in a browser, shows a short error

What you see: a line that says **POST to /mcp**. Why: the MCP address is for assistants, which send their requests with POST; a browser opens a page with GET, and Nexsus answers that with this line.

1. Close the tab: nothing is wrong with your workspace.
2. Give the address to your assistant instead, as its guide says.
3. To see your workspace in a browser, open [your dashboard](https://dash.nexsus.com.au/login).

## 6. Nexsus refuses a request

What you see: your assistant says Nexsus refused what it asked. Why: Nexsus checks every write before it saves it. [Refusals that teach](/features/refusals-that-teach.html) says how to read one.

1. Ask your assistant which class the refusal names, and to read that class in the [refusals reference](/docs/reference/refusals.html): `DESCRIBE refusals`, read with nexsus_reference, as the [reference](/documentation.html) says.
2. Refusals you may meet in a first session, each in the reference's own words:
    - [`STALE_BASE`](/docs/reference/refusals.html#STALE_BASE): Read the true head and retry.
    - [`PROPERTY_DOMAIN`](/docs/reference/refusals.html#PROPERTY_DOMAIN): Supply a value in the declared property domain.
    - [`ENDPOINT_CHAIN_UNKNOWN`](/docs/reference/refusals.html#ENDPOINT_CHAIN_UNKNOWN): This was not done: one end of the link does not exist. Check both record codes and try again.
    - [`CALL_TIMEOUT`](/docs/reference/refusals.html#CALL_TIMEOUT): This took too long and was stopped, so nothing was changed. Ask for less at once - fewer rows or a narrower filter - and try again.
    - [`APPEND_ONLY`](/docs/reference/refusals.html#APPEND_ONLY): This was not done: saved history cannot be changed or removed. Make the change as a new write instead.
    - [`CREDENTIAL_UNKNOWN`](/docs/reference/refusals.html#CREDENTIAL_UNKNOWN): This connection is not signed in with a key the service knows, so nothing was run. Connect again and sign in, or use an active API key.
    - [`WRONG_VERB`](/docs/reference/refusals.html#WRONG_VERB): Use the tool that owns this statement.
    - [`UNKNOWN_FIELD_NAME`](/docs/reference/refusals.html#UNKNOWN_FIELD_NAME): Use the current name or a schema history read.
    - [`MODEL_UNKNOWN`](/docs/reference/refusals.html#MODEL_UNKNOWN): This was not found: there is no model with that name. Check the name and try again.
    - [`REPLY_TOO_LARGE`](/docs/reference/refusals.html#REPLY_TOO_LARGE): The answer is too long to send in one reply. Ask for fewer rows at a time with LIMIT and OFFSET, then ask for the next page. One long record is read in parts: SELECT &lt;field&gt; FROM PARTS('&lt;record code&gt;'), one part at a time.
3. Ask your assistant to do what the refusal says to do instead.

## 7. A reply is too large

What you see: your assistant says a value is too long to read in one reply. Why: one reply has a size limit. One reply carries at most 60,000 characters. A longer value is read back in parts: the refusal names the statement to send.

1. Ask your assistant to read the value in parts, as the refusal names: `SELECT <field> FROM PARTS('<code>') LIMIT 1 OFFSET 0`.
2. Then the next parts: OFFSET 1, 2 and on, until no part is left.
3. Ask it to put the parts together before it answers.

## Next

Back to [Documentation](/docs/index.html).
