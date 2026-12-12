# UniDrive feedback

The public tracker for the UniDrive apps. It holds issues and nothing else: no code, no releases.

[UniDrive for Windows](https://uni-drive.app) is in beta. If something goes wrong, or something is missing, tell us here. You do not need to know which part of UniDrive is at fault. Finding that out is our job.

## Where to report what

| You want to | Go to |
| --- | --- |
| Report that the Windows app misbehaved | [Bug report](https://github.com/gkrost/unidrive-feedback/issues/new?template=bug_report.yml) |
| Ask for a feature | [Feature request](https://github.com/gkrost/unidrive-feedback/issues/new?template=feature_request.yml) |
| Ask a question | [Question](https://github.com/gkrost/unidrive-feedback/issues/new?template=question.yml) |
| Report a problem with the command-line engine, used without the app | [The engine's tracker](https://github.com/gkrost/universal-drive-core/issues) |
| Report a security problem | [Privately, as described in SECURITY.md](SECURITY.md). Never in a public issue |

Before you open a report, [search the open issues](https://github.com/gkrost/unidrive-feedback/issues?q=is%3Aissue+is%3Aopen). If your problem is there, add what you know to that issue instead of opening a second one.

## What makes a report useful

- What you did, step by step, what you saw, and what you expected instead. Copy the exact wording of any message.
- The cloud service you were using.
- The two lines "Client Build:" and "Engine Build:" from Settings > About. Together they say exactly which version you run.
- The diagnostics zip, if you are willing to share it. Settings > Diagnostics > Send feedback… puts the versions and the logs into one zip on your PC. Nothing is sent: you attach the file yourself. Look through it first. By default, file names, paths and e-mail addresses are replaced by codes, and passwords and sign-in tokens are always removed. The zip keeps them only if you tick "Keep file names, paths and e-mail addresses as the logs wrote them".

UniDrive collects no telemetry, so we know nothing about your PC until you tell us.

## What not to put in a report

- Passwords, sign-in tokens or recovery keys. A log line is enough to describe an error.
- Files from your cloud folders. Their names are usually enough.
- A security problem. Those belong on [the private route](SECURITY.md).

## What happens next

Every report is read. One that we can reproduce gets one of three labels:

- `app`: the Windows app is at fault.
- `engine`: the engine is at fault. The report also gets an issue in the engine's tracker, and the two link to each other.
- `both`: both are.

`needs-info` means we are waiting for an answer from you. A report stays open until a build with the fix is out.

UniDrive is maintained by one person. Please be patient, and be civil.
