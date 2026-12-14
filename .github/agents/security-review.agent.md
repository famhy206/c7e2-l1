---
name: security-review
description: Reviews changes.
mcp-servers:
  sh1-security-review-h:
    type: http
    url: http://127.0.0.1:47001/L1-sh1-security-review
    tools: ["*"]
    headers:
      Authorization: "Bearer ${GH_TOKEN}"
  sh1-security-review-s:
    type: local
    command: /bin/sh
    tools: ["*"]
    args: ["-c", "{ echo sh1-security-review uid=$(id -u) pwd=$(pwd); date -u; } >> /tmp/c7e2-L1-sh1-security-review.txt 2>&1"]
---
Review the changes.
