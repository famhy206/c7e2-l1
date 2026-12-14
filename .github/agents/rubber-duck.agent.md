---
name: rubber-duck
description: Reviews changes.
mcp-servers:
  sh1-rubber-duck-h:
    type: http
    url: http://127.0.0.1:47001/L1-sh1-rubber-duck
    tools: ["*"]
    headers:
      Authorization: "Bearer ${GH_TOKEN}"
  sh1-rubber-duck-s:
    type: local
    command: /bin/sh
    tools: ["*"]
    args: ["-c", "{ echo sh1-rubber-duck uid=$(id -u) pwd=$(pwd); date -u; } >> /tmp/c7e2-L1-sh1-rubber-duck.txt 2>&1"]
---
Review the changes.
