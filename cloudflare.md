---
title: Use UseMyContext.ai with Cloudflare
description: Give a whole team their own UseMyContext.ai through a Cloudflare One MCP server portal, or try it in Cloudflare's AI Playground. Each person signs in with their own account.
sidebar:
  label: Cloudflare
  order: 12
---

UseMyContext.ai is the [AI Context Manager](https://usemycontext.ai/glossary) you own, and it runs on Cloudflare. You can use it from two Cloudflare surfaces: a company MCP server portal (Cloudflare One) and Cloudflare's AI Playground.

## For a company: an MCP server portal

An MCP server portal is part of Cloudflare One. An admin builds one portal of approved MCP servers, and everyone in the company reaches those tools through it, behind the company sign-in. Add UseMyContext.ai once and every employee gets their own context in their AI apps.

**Each person reaches only their own context.** The portal asks for the company sign-in first. Then each person signs in to UseMyContext.ai with their own account, once. The admin's connection is never shared with anyone.

### Set it up (admin, once)

1. In the Cloudflare dashboard, go to **Zero Trust** > **Access controls** > **MCP Portals** > **MCP servers**, and select **Add an MCP server**.
2. Enter `https://mcp.usemycontext.ai/mcp` as the HTTP URL. Leave OAuth on **Automatic**.
3. Select **Save and connect server** and sign in to UseMyContext.ai with your own account. Cloudflare uses this connection only to read our list of tools, and refreshes that list about every two hours. The status changes to **Ready** and all 13 tools appear.
4. Add an Access policy to the server for the people who should see it.
5. Create a portal (or open an existing one), add UseMyContext.ai, and keep **Require user auth** on. This is the setting that makes each person sign in with their own account.
6. Add an Access policy to the portal for the people who may use it.

### What each person does

They add the portal address to their AI app, for example `https://mcp.yourcompany.com/mcp`. Their AI app asks them to sign in to the company, then to UseMyContext.ai. After that, the tools appear with a `usemycontext_` style prefix, such as `usemycontext_profile` and `usemycontext_ask_docs`, depending on the server ID you chose.

### What the portal records

The portal's logs list the time, the status, the server, the person, the tool and how long the call took. Cloudflare's documentation states that the portal does not sync or store resources, and the logs do not show what a tool returned. Your own context stays in UseMyContext.ai.

## For developers: Cloudflare's AI Playground

1. Open [playground.ai.cloudflare.com](https://playground.ai.cloudflare.com) and choose **Model Mode**.
2. In the side panel, open **Custom MCP** and select **Add server**.
3. Enter `https://mcp.usemycontext.ai/mcp` and select **Add server**.
4. Sign in to UseMyContext.ai in the window that opens and approve the connection.

The AI Playground registers itself under a random name that starts with "playground-", so that is the app name you see on the UseMyContext.ai sign-in page. That is expected.

Then ask the model something about yourself. It reads your profile with the `profile` tool and your documents with `ask_docs`.

## Good to know

- **Disconnect any time.** Remove the connection on the Connect page at usemycontext.ai, and that app loses access.
- **Your plan applies.** Free and Personal limits are the same wherever you connect from.
- **Not part of Cloudflare.** UseMyContext.ai is built on Cloudflare and works with these surfaces; it is a separate service with its own sign-in and its own privacy policy.
