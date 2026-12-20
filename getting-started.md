---
title: Getting started
description: Create your account inside the first OAuth approval, make your first connection, and try the read-only demo account before creating your own context.
sidebar:
  order: 2
---

## Three steps, once

UseMyContext.ai is the [AI Context Manager](https://usemycontext.ai/glossary) you own: bring your data, we run the intelligence, and you use it everywhere. Setting it up takes three steps.

1. **Sign in.** Email and a one-time code. No password, no API key.
2. **Add context.** Write or upload what your AI should know, and approve it. How: [Add your context](https://usemycontext.ai/docs/add-context).
3. **Connect.** One click in [Claude's directory](https://claude.ai/directory/connectors/usemycontext) or [ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6a62cbc0ff488191890ba6370456e73e). One paste anywhere else.

The rest of this page is step 1 and step 3 in detail. Step 2 has its own page: [Add your context](https://usemycontext.ai/docs/add-context).

## Create your account

Start right here - enter your email, type the one-time code we send you, and your account is created. You can also do this on the web or inside the OAuth approval when you connect a client (all three end in the same account).

<div class="umc-signup" data-source="docs-getting-started"></div>

<script src="/embed.js" defer></script>

## Your account is created in the connect flow

You do not need to sign up before connecting a client. When a client first reaches the server, an OAuth approval page opens in your browser: enter your email, type the one-time code we send you, and approve the client. If the email is new to us, that first sign-in creates your account - there is no separate registration step, and no API key or password anywhere in the flow.

You can also sign in first at [usemycontext.ai](https://usemycontext.ai) with the same email and one-time code; either order ends in the same account.

## First connect

<div class="cc-box cc-compact" style="background:#F6F0E2;border-radius:12px;padding:12px 14px;display:flex;align-items:center;justify-content:space-between;gap:14px;flex-wrap:wrap;margin:0 0 18px">
  <span style="font-size:14px;color:#1B1B17;line-height:1.4">One click to add from the Claude Directory.</span>
  <a href="https://claude.ai/directory/connectors/usemycontext?via=docs" target="_blank" rel="noopener" style="flex:none;background:#1F3D2B;color:#FAF6EC;font-weight:600;font-size:13px;text-decoration:none;padding:8px 15px;border-radius:999px">Connect to Claude</a>
</div>

Using Claude on the web or desktop? That listing is our Community-tier Claude Directory listing - open it, click Connect, and approve the OAuth screen. No URL to paste. For every other client:

1. Pick your client on [Connect your client](https://usemycontext.ai/docs/connect) and add the server address `https://mcp.usemycontext.ai/mcp` (the universal JSON is on the [overview](https://usemycontext.ai/docs)).
2. Approve the OAuth screen that opens in your browser.
3. Your context starts empty, and your AI sets it up right there in the chat: it first helps with whatever you came for, then makes one offer in your language, either a short draft of what it already knows about you to okay with one yes or, if it knows nothing yet, one easy question (what you do and what you are working on right now). On a private profile you have not shared, what you okay or answer saves straight to your profile, where you can edit or delete it any time (anything else your AI suggests later waits for your approval). Not in the mood? Say no and build it later at [usemycontext.ai](https://usemycontext.ai) instead: answer a short personalized interview, upload your documents, or connect your web presence - you review and approve what goes in either way. Files, uploads and settings always live at [usemycontext.ai](https://usemycontext.ai).
4. From then on, every conversation in that client starts with your context. Ask it what it knows about you to see your context in action.
5. After connecting, add your clouds: on the Cloud page, press **+ Add a cloud** and connect Dropbox, Google Drive, kDrive or Notion, on every plan. How: [Clouds](https://usemycontext.ai/docs/clouds).

Each connection appears on your Connect page, where you can revoke it (or all clients at once) at any time.

## Try the demo account

Want to see a working context before creating your own? Sign in with the demo account two ways: on the web at [usemycontext.ai](https://usemycontext.ai) (the "Try the live demo" button), or at the OAuth sign-in when you connect an MCP client to `https://mcp.usemycontext.ai/mcp`. Use `demo@usemycontext.ai` with code `424242`. It is a shared, read-only demo account.
