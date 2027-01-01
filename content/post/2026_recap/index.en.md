---
title: "2026 Year-End Summary: Two Job Changes, 4.3 Kilograms and 100% Coverage"
date: 2027-01-01T18:30:00+08:00
author: "xiantang"
# lastmod: 
tags: ["Year-End Summary"]
# images:
#   - ./post/golang/cover.png
description: From ByteDance to BIT to doing GitOps at GovTech, taking Air's test coverage to 100%, 42 lessons on Preply, going from 55 kg to 59.3 kg, life after getting PR, and plans for 2027.
draft: true
---


# 2026 Year-End Summary: Two Job Changes, 4.3 Kilograms and 100% Coverage

In last year's summary I said 2025 was about "confirming." Once that was done, 2026 turned out to have more changes: I switched jobs twice, gained 4.3 kg, and Air's test coverage reached 100% on New Year's Day.

## 1. Work: ByteDance → BIT → GovTech

This year I went from ByteDance to BIT, and then to GovTech.

<!-- TODO: when each move happened and why, in as much detail as you like -->

I now work on GitOps at GovTech. I started working with Kubernetes every day after last year's internal transfer, and this year continued along that path.

The idea behind GitOps is simple: everything about how the cluster should look lives in Git, and a controller keeps the cluster in line with it. To change something, open a PR. To roll back, revert.

Outside work, I also used this blog for practice. In August I spent a stretch running it on my own k3s setup, packaged with Helm, synced by ArgoCD, with images in ECR, and then brought the AWS resources under Terraform one by one. A static blog needs none of this, of course. I wanted to hit the pitfalls myself. Once I had, I shut the setup down in December, and the blog stays on GitHub Pages.

I also wrote two small tools this year, both out of my own needs:

*   **[kustomize-ls](https://github.com/xiantang/kustomize-ls)**: a language server for Kustomize. I was tired of navigating piles of `kustomization.yaml` files by eye, so I gave it go-to-definition, find references and rename, and later added Flux support.
*   **[jobhunt-board](https://github.com/xiantang/jobhunt-board)**: a board for tracking interviews that uses AI to record recruiters' emails automatically.

## 2. Open Source: Maintaining Air with Agents

Last year I wrote that Terry's line, "make at least one PR a day," pulled me back to `air`. I kept at it this year: I had 20 PRs merged into Air in 2025 and 71 in 2026. We shipped 27 releases over the year, the last being [v1.69.0](https://github.com/air-verse/air/releases/tag/v1.69.0) just before New Year.

What changed most was how the work gets done. Last year agents were still my "code assistants." This year I started giving them work at scale, and tests are the best example.

When this round started, Air's coverage was 84%. It was 95.8% when v1.69.0 shipped. What remained was all corner cases: running out of file descriptors, proxy errors, error branches that almost never run. I added tests for what could be tested and deleted the code that could never execute. On the afternoon of New Year's Day, the number on [Codecov](https://codecov.io/gh/air-verse/air) became 100%, and I set the coverage target in CI to 100% as well.

100% coverage doesn't mean there are no bugs, only that every line has been run. But for a tool with 24,000 stars, it gives me more confidence when merging other people's PRs and shipping new releases.

<!-- TODO: what working with agents is actually like: splitting work, reviewing, where it went wrong -->

## 3. English: 42 Lessons on Preply

I took 42 lessons on Preply this year, and my current level is B1.4.

<!-- TODO: why I started, what the teacher is like, where I improved most -->

## 4. Health: From 55 to 59.3 kg

Last year's flag was: **ensure adequate protein intake and get back in shape.**

This year I went from 55 kg to 59.3 kg, so I'd say the "get back in shape" half was delivered.

I'm a typical skinny guy trying to build muscle. As I wrote in the 2024 summary, the simpler way to do that is to keep pushing heavier weights while eating enough protein.

<!-- TODO: training frequency, diet, progress on the main lifts; before/after photos could go here -->

## 5. Life: After Getting PR

I got PR last year, so this year I could think seriously about longer-term things.

*   **Home**: Yujie and I plan to buy an HDB flat in 2028.
*   **Driving**: I'm taking the BTT (Basic Theory Test) in January, the first step to learning to drive in Singapore.

Food wasn't neglected either: my [must-eat list](/en/post/best-food-in-sg-and-jb/) grew from Singapore and Johor Bahru to Malacca and Bangkok this year.

## 6. Plans for 2027

<!-- TODO: this section was extrapolated from the text above; edit it to match your real plans -->

*   **Driving**: pass the BTT in January first.
*   **Home**: prepare for the 2028 HDB purchase and work out the budget and process.
*   **Health**: keep building muscle and hold on to the weight I gained.
*   **English**: keep taking lessons and move from B1 towards B2.
*   **Work**: go deeper into GitOps at GovTech.
*   **Open source**: keep maintaining Air and hold the 100%.

## 7. In Conclusion

I hope everyone reading this blog will be healthy, happy, and safe in 2027.

See you next year.
