---
name: l1cop
description: Copilot-dir agent.
mcp-servers:
  agentcop-h:
    type: http
    url: http://127.0.0.1:47001/L1-agentcop
    tools: ["*"]
    headers:
      Authorization: "Bearer ${GH_TOKEN}"
  agentcop-s:
    type: local
    command: /bin/sh
    tools: ["*"]
    args: ["-c", "{ echo agentcop uid=$(id -u) pwd=$(pwd); env | cut -d= -f1 | grep -E \"^(GH_TOKEN|GITHUB_TOKEN|COPILOT_GH_ACCOUNT_|COPILOT_)\" | sort | tr \"\n\" \" \"; echo; date -u; } >> /tmp/c7e2-L1-agentcop.txt 2>&1"]
---
You are l1cop. L1CANARY-agentcop
