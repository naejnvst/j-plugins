# Upstream sources

Copies of outside code J uses. Updated only after the monthly check finds nothing malicious.

| Copy | Upstream | Checked upstream version |
|---|---|---|
| plugins/discord | anthropics/claude-plugins-official, external_plugins/discord | commit d0d514288960e7a78e1a76e4a3ec694416458726 |
| plugins/avoid-ai-writing | wshobson/agents, plugins/avoid-ai-writing | commit 31c8c6b062bfdd68486c5af0792d050ea0157213 |
| plugins/arm-cortex-microcontrollers | wshobson/agents, plugins/arm-cortex-microcontrollers | commit 31c8c6b062bfdd68486c5af0792d050ea0157213 |
| plugins/watch | bradautomates/claude-video: .claude-plugin/plugin.json, hooks, skills/watch, LICENSE | tag v0.3.2, commit 03ceb42f7fa2c4439aca01752118044baabffb8f |

Local changes:
- discord: server.ts replaces the bot's @mention with "janpie" (one line, in the message handler).

Retired (in _archive/, no longer listed or checked): teach (J did not want it, 2026-12-10).
