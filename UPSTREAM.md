# Upstream sources

Copies of outside code J uses. Updated only after the monthly check finds nothing malicious.

| Copy | Upstream | Checked upstream version |
|---|---|---|
| plugins/discord | anthropics/claude-plugins-official, external_plugins/discord | commit d0d514288960e7a78e1a76e4a3ec694416458726 |
| plugins/avoid-ai-writing | wshobson/agents, plugins/avoid-ai-writing | commit 31c8c6b062bfdd68486c5af0792d050ea0157213 |
| plugins/arm-cortex-microcontrollers | wshobson/agents, plugins/arm-cortex-microcontrollers | commit 31c8c6b062bfdd68486c5af0792d050ea0157213 |
| plugins/teach/skills/teach | mattpocock/skills, skills/productivity/teach | commit 1fffdf0c54d934d4cde43044cdf7477ec5284dfd |

Local changes:
- discord: server.ts replaces the bot's @mention with "janpie" (one line, in the message handler).
- teach: wrapped as its own plugin (plugins/teach/.claude-plugin/plugin.json written by J's hub); the skill files are unchanged.
