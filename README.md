# Claude marketplace demo

This repository contains a standalone demo plugin. It does not use external connectors or project data.

To test organization sync, add this repository in Claude under **Organization settings > Plugins & skills > Add > Sync from GitHub**, enable **Sync automatically**, and make the plugin available to the test account. In a new Claude chat, select `/marketplace-smoke-test:git-sync-check`. The expected response is `Git marketplace demo 1.0.0`.

To test an automatic update, change both the plugin manifest version and the skill's response, push to the default branch, and verify that a new chat returns the new version without uploading a ZIP or triggering a manual sync.

For a separate local test in a Claude Code session, run `/plugin install marketplace-smoke-test --marketplace bbellati/claude-plugins`.
