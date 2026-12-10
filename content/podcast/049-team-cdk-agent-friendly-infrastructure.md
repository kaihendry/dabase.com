---
title: "Team CDK: agent-friendly infrastructure"
date: "2026-12-10T09:18:02Z"
description: "Kai Hendry and Vincent De Smet on why CDK is the most agent-friendly way to build cloud infrastructure: conformance validation that scales, and AWS CDK without CloudFormation."
image: "https://dabase.com/podcast/images/049-team-cdk-agent-friendly-infrastructure.jpg"
thumbnail: "https://dabase.com/podcast/images/049-team-cdk-agent-friendly-infrastructure-wide.jpg"

podcast:
  episode: 49
  season: 1
  episodeType: "full"
  duration: 3228
  audioUrl: "https://dabase.com/podcast/audio/049-team-cdk-agent-friendly-infrastructure.mp3"
  audioSize: 77475604
  youtubeId: "28efDo2QrtE"
  youtubeUrl: "https://www.youtube.com/watch?v=28efDo2QrtE"
  transcriptSource: "transcribed per speaker from the edited recording, with technical-name corrections"
---

Kai Hendry is team CDK, and Vincent De Smet is to blame. Vincent argues that CDK is the most agent-friendly way to build cloud infrastructure, because its guardrails are code that agents can run, and they scale. Conformance validation with [CDK Nag](https://github.com/cdklabs/cdk-nag), [@cdklabs/cdk-validator-cfnguard](https://github.com/cdklabs/cdk-validator-cfnguard) and the offline [@aws/cloudformation-validate](https://github.com/aws-cloudformation/cloudformation-validate) runs at synth time, while [Mixins](https://docs.aws.amazon.com/cdk/v2/guide/mixins.html) and [Aspects](https://docs.aws.amazon.com/cdk/v2/guide/aspects.html) apply policy across whole stacks. Vincent shows [Pahud's post](https://dev.to/pahud/stop-waiting-10-minutes-to-fail-how-cdk-comprehensive-validation-catches-misconfigurations-before-1907) on why nobody, least of all an agent, should wait ten minutes for a CloudFormation deploy to fail.

The other theme is AWS CDK without CloudFormation. Platform teams already run Terraform for Datadog, Cloudflare and Databricks, while application teams want AWS CDK's high-level constructs. Vincent's bridge synthesises CDK apps to Terraform instead of CloudFormation, using Cloud Control and the AWSCC provider plus a polyfill for CloudFormation's functions. It passes `terraform validate` on 1,344 of AWS CDK's integration tests, and Vincent credits Fable with making it feasible because the work verifies itself. Kai will be amazed if it works.

Along the way: Kiro Crew, Kai's surprise at [how well Qwen runs locally](https://www.youtube.com/watch?v=r_yhs62P_fk), sharing AI with the family, ChatGPT's Dot picking up what Vincent's Hermes agent reviewed, HashiCorp's leaked provider-signing key, and Vincent's Singapore workshop rebuilt in WebAssembly. Recorded on 9 December 2026.

## Chapters

- [00:00](https://youtu.be/28efDo2QrtE?t=0) Team CDK: AWS CDK plus CDK Terrain
- [00:58](https://youtu.be/28efDo2QrtE?t=58) Executable guardrails so agents can check their own work
- [04:30](https://youtu.be/28efDo2QrtE?t=270) The re:Invent learning path and the AWS Ops Agent
- [07:04](https://youtu.be/28efDo2QrtE?t=424) Express mode versus Terraform's operational knobs
- [08:33](https://youtu.be/28efDo2QrtE?t=513) Conformance validation: CDK Nag, CFN Guard and offline checks
- [11:07](https://youtu.be/28efDo2QrtE?t=667) Why Vincent still uses Kiro Crew
- [15:30](https://youtu.be/28efDo2QrtE?t=930) Qwen running locally, and AI for the family
- [18:42](https://youtu.be/28efDo2QrtE?t=1122) ChatGPT's Dot and Vincent's Hermes agent
- [23:30](https://youtu.be/28efDo2QrtE?t=1410) How the Singapore workshop went
- [25:51](https://youtu.be/28efDo2QrtE?t=1551) The workshop rebuilt in WebAssembly
- [27:56](https://youtu.be/28efDo2QrtE?t=1676) Strongly typed infrastructure
- [29:41](https://youtu.be/28efDo2QrtE?t=1781) Why bridge AWS CDK to Terraform?
- [31:00](https://youtu.be/28efDo2QrtE?t=1860) HashiCorp's leaked signing key and lock files
- [32:30](https://youtu.be/28efDo2QrtE?t=1950) Platform teams, Cloudflare and the data team
- [35:24](https://youtu.be/28efDo2QrtE?t=2124) AWS CDK without CloudFormation
- [39:05](https://youtu.be/28efDo2QrtE?t=2345) Integration tests and the AWS emulator
- [40:49](https://youtu.be/28efDo2QrtE?t=2449) Cloud Control and the AWSCC provider
- [44:14](https://youtu.be/28efDo2QrtE?t=2654) A CloudFormation-compatibility polyfill
- [46:03](https://youtu.be/28efDo2QrtE?t=2763) What agents gain: enums instead of magic strings
- [49:48](https://youtu.be/28efDo2QrtE?t=2988) Config Management Camp and selling the idea

## Mentioned

- Pahud's [Stop Waiting 10 Minutes to Fail: How CDK Comprehensive Validation Catches Misconfigurations Before Deploy](https://dev.to/pahud/stop-waiting-10-minutes-to-fail-how-cdk-comprehensive-validation-catches-misconfigurations-before-1907)
- [CDK Nag](https://github.com/cdklabs/cdk-nag), [@cdklabs/cdk-validator-cfnguard](https://github.com/cdklabs/cdk-validator-cfnguard) and [@aws/cloudformation-validate](https://github.com/aws-cloudformation/cloudformation-validate)
- CDK [Mixins](https://docs.aws.amazon.com/cdk/v2/guide/mixins.html) and [Aspects](https://docs.aws.amazon.com/cdk/v2/guide/aspects.html)
- AWS Skill Builder's [re:Invent 2026 launch announcements learning plan](https://skillbuilder.aws/learning-plan/UDRMNAN4C1/aws-reinvent-2026-launch-announcements-learning-plan/Z7S3CDGB17)
- Kai's video, [Qwen4-35B on a 48 GB MacBook Pro is FINALLY usable](https://www.youtube.com/watch?v=r_yhs62P_fk)
- [CDK Terrain](https://cdktn.io/) and [TerraConstructs](https://terraconstructs.dev/)
- The [Terraform AWSCC provider](https://registry.terraform.io/providers/hashicorp/awscc/latest) and the [AWS Cloud Control API](https://aws.amazon.com/cloudcontrolapi/)
- The [AWS emulator](https://github.com/aws/aws-emulator)
- [Config Management Camp](https://cfgmgmtcamp.org/)

[Watch on YouTube](https://www.youtube.com/watch?v=28efDo2QrtE) · [Browse episodes and subscribe](https://dabase.com/podcast/)

## `summarize "https://youtu.be/28efDo2QrtE" --timestamps --slides`

Kai Hendry and Vincent De Smet discuss why AWS CDK suits AI agents, and Vincent's proof-of-concept bridge that runs AWS CDK apps without CloudFormation, deploying them through Terraform or OpenTofu. They also cover AI assistants, local models and Vincent's workshop.

### [00:00:00](https://youtu.be/28efDo2QrtE?t=0) Why CDK works for agents

Kai assumes AWS CDK is for AWS and CDK Terrain (CDKTN) for everything else; Vincent wants both combined.

Vincent argues that **CDK is the most agent-friendly way to build cloud infrastructure because it gives agents fast, executable feedback, so they can verify their own work**. He contrasts this with a work setup that merges YAML from several places without schemas, where agents waste tokens working out whether the result is valid.

His case rests on:

- **Typed constructs**, which expose invalid configuration early
- **Mixins and Aspects**, which hook capabilities and checks into CDK code
- **Conformance validation**, such as compliance packs and linting

Citing Gregor Hohpe, he also argues that platform teams shouldn't restrict users to less capable templates, but should keep the capabilities and add executable guardrails.

### [00:07:04](https://youtu.be/28efDo2QrtE?t=424) Validation and CloudFormation trade-offs

Vincent says many people dislike Express mode because it skips validation entirely. Kai disagrees with that characterisation: in his experience, it usefully bypasses CloudFormation's clunkiness when updating Lambda. Vincent praises Terraform's fine-grained operational controls, and Kai counts CDK's reliance on CloudFormation as a disadvantage.

Vincent counters that CDK offers more checks: **cdk-nag** flags issues such as IAM wildcards, **CloudFormation Guard** rule packs enforce policies, and an open-source, Rust-based **offline CloudFormation validator** checks output without deploying. He is trying some of these in his infrastructure-as-code benchmark to assess what agents build.

[![Pahud's post on CDK comprehensive validation: Stop Waiting 10 Minutes to Fail](/podcast/slides/28efDo2QrtE/youtube-28efDo2QrtE/slide_0002_538.28s.png)](https://youtu.be/28efDo2QrtE?t=538)

### [00:10:39](https://youtu.be/28efDo2QrtE?t=639) Agent tools and assistants

Vincent likes Kiro Crew's interface, advice, local knowledge graph and user control, and wants to drive it with various models and harnesses. Kai says a locally run Qwen model now works well enough to make him feel less dependent on subscriptions, and his son and nephew use it through the Pi coding agent.

Vincent's family shares a ChatGPT plan. He describes OpenAI's Dot sending unprompted reminders and pull request advice, which he suspects draws on Hermes's reviews through his shared login. Kai suggests it may simply be reading GitHub, and a later example involving a public repository lends that some support.

### [00:23:30](https://youtu.be/28efDo2QrtE?t=1410) The strongly typed infrastructure workshop

Vincent says many attendees completed his Singapore workshop, where each got a browser editor and AWS emulator. It cost about $10 for roughly 20 people. A contact, Eduardo, then rebuilt it to run entirely in the browser using WebAssembly.

Kai questions the focus on hand-coding. Vincent replies that type hints help junior engineers and also give AI immediate feedback on mistakes, although type checking misbehaved in the demo.

[![The CDK Terrain TypeScript workshop rebuilt to run in the browser with WebAssembly](/podcast/slides/28efDo2QrtE/youtube-28efDo2QrtE/slide_0004_1614.04s.png)](https://youtu.be/28efDo2QrtE?t=1614)

### [00:30:00](https://youtu.be/28efDo2QrtE?t=1800) AWS CDK without CloudFormation

Vincent's motivation is that platform teams often need Terraform for Datadog, Cloudflare or Databricks, while application teams want AWS CDK's high-level constructs. (He also reports that HashiCorp's provider-signing key was leaked, and advises using Terraform lock files.)

The bridge synthesizes AWS CDK apps into Terraform configuration and adapts the CLI to deploy it, keeping asset bundling and publishing. It relies on the Cloud Control-based AWSCC provider, plus a CFN compat provider that replicates CloudFormation functions.

Vincent says HashiCorp's earlier adapter never worked properly, and credits Fable with making this one feasible because the task is self-verifiable. He reports passing 1,344 of about 1,500 AWS CDK integration tests at the `terraform validate` level. About 40 CDK apps apply successfully against the AWS emulator, but he has yet to run the suite with `terraform apply` on a real AWS account. Kai is sceptical.

[![Vincent's diagram of the bridge: a CDK app synthesised through CDKTN core to Terraform or OpenTofu and the AWSCC provider](/podcast/slides/28efDo2QrtE/youtube-28efDo2QrtE/slide_0005_2152.08s.png)](https://youtu.be/28efDo2QrtE?t=2152)

### [00:45:48](https://youtu.be/28efDo2QrtE?t=2748) Benefits and next steps

Vincent says Terraform users would gain TypeScript or Python constructs, with enums replacing "magic strings" so agents can check values. References could also cross libraries, for example passing a Lambda ARN directly into a Datadog monitor, keeping infrastructure, code and monitoring together.

It remains a **proof of concept** built on a patched AWS CDK fork. Wider adoption depends on upstream changes and acceptance by the AWS CDK team, and Python support would be complicated. Vincent plans to present it at Config Management Camp with a website and workshop. Kai calls it unproven but worthwhile, and urges him to sell the operational benefits.

*Model: cli/claude/sonnet. Reviewed for names, attribution and timing. Generated from the approved recording's timed transcript; slides from the uploaded video.*
