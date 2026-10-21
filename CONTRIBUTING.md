# Contributing to the Reference

Use English, UTF-8, LF, a final newline and no trailing whitespace. Organize
references by owning package and task, following Sia.NET Wiki development history.
Link shared contracts instead of duplicating them. Record the source commit
when updating a development reference; do not describe an unmerged workspace
candidate as master behavior.

Read actual project files and public APIs. State call order, ownership,
thread/context requirements, exceptions and limitations that affect consumers.
Use complete compilable examples or label fragments and their required inputs.
Native handles, acquired assets, transient composition and serialized data have
different ownership; copied references do not transfer it.

For validation, use workspace-local .NET after workspace environment setup.
From the workspace root, the repository contains these check entry points:

```powershell
./.dotnet/dotnet.exe build Sia.Engine/Sia.Engine.slnx -c Release
./.dotnet/dotnet.exe test Sia.Engine/Sia.Rendering.Debug.Tests/Sia.Rendering.Debug.Tests.csproj -c Release
```

These are available commands, not a claim they ran for this documentation update.
Build Examples separately. Browser/AOT publication, GPU output, queue lifetime,
asset delivery and performance require their own evidence. Do not describe a
CPU check as GPU or whole-system acceptance.

Keep each Wiki checkout independent. Inspect its staged/unstaged changes before
commit; follow workspace contribution and signing rules. The requested editing
branch is `dev`. Publishing this branch or updating Wiki master is a separate
operation requiring explicit authorization.
