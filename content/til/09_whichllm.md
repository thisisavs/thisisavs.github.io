---
title: "whichllm - Find local models that fit your device"
date: 2026-06-06
lastmod: 2026-06-06
tags:
  - llm
  - local-llm
  - gpu
  - cli
  - ai
draft: false
---

# whichllm

Came across [whichllm](https://github.com/Andyyyy64/whichllm), a nice new tool to figure out the best local model that fits on my devices.

No need to install it into a project. We can run the tool directly to get recommendations.

## Run without installing on your own device

Run the recommendation command once, with no project setup.

```bash
uvx whichllm@latest
```

## Simulate any GPU

Simulate a GPU before buying hardware.

```bash
uvx whichllm@latest --gpu "RTX 4090"
```

## Run results on Apple MacBook Pro

Date: 2026-06-06

![whichllm run results on Apple MacBook Pro](/til-images/whichllm-macbook-pro-2026-06-06.png)

## More commands

See [common workflows](https://github.com/Andyyyy64/whichllm/tree/main#common-workflows) for more features and command examples.
