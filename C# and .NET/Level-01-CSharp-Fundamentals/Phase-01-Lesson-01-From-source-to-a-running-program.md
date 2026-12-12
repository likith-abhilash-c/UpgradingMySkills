[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson · course entry](../00-Start-Here.md) · [Next Lesson →](../Level-01-CSharp-Fundamentals/Phase-01-Lesson-02-Values-references-and-equality.md)

# 01 · From source to a running program

**Level 01 / Phase 01 / Lesson 01** · 🟡 In Progress

| Study plan | Details |
|---|---|
| Prerequisite | Basic file and terminal navigation. No previous C# experience required. |
| Time including practice | 2 hours |
| Difficulty | Beginner |
| Interview importance | High |

## Learning objective

**Why does a successful build still leave room for failure?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

C# is the language. The SDK supplies the compiler, templates and build tools. A project file names a target framework, which determines the APIs available at compile time. The runtime executes managed code and the libraries provide operations such as Console.WriteLine.

## How it works

Source + project → restore package graph → compile into an assembly with intermediate language and metadata → runtime loads types → JIT compiles methods as needed. Top-level statements become an entry point. Native AOT moves compilation ahead of launch.

## First session walkthrough

Start in a fresh practice directory outside the notes. Open PowerShell there. The SDK is like a workshop containing the tools used to make a product. The runtime is the machinery needed while that product operates. The analogy ends where publishing bundles the machinery with the product.

| Artifact | What to inspect |
|---|---|
| Program.cs | Your source. A semicolon ends the call statement. |
| DispatchLab.csproj | OutputType selects an executable and TargetFramework selects net11.0. |
| obj | Generated build inputs such as project.assets.json. Avoid editing them. |
| bin/Debug/net11.0 | The compiled DLL, runtime configuration and launch artifacts. |

```csharp
Console.WriteLine("Ready");
```

Console is a library type in System. WriteLine is a static method, so the call needs no Console instance. Parentheses supply an argument. Double quotes delimit the string. The method writes a line to standard output. The default console template imports System through implicit global usings.

**Troubleshooting drill** — If dotnet is missing, inspect your PATH and reopen the terminal after SDK installation. If net11.0 is rejected, compare dotnet --list-sdks with dotnet --version inside the project. A global.json in an ancestor can select a different SDK. If no project is found, check the current directory for a .csproj.

**Check yourself** — Does dotnet run always execute newly edited source? Normally the command builds first, but --no-build explicitly skips that step. Does every compilation failure mean the runtime is broken? A syntax error can prevent execution before the runtime is ever asked to launch the new program.

## Prediction and implementation

Use PowerShell in a practice directory. Predict the outcome before reading the explanation.

```powershell
dotnet --info
dotnet new console -n DispatchLab -f net11.0
Set-Location DispatchLab
dotnet build
dotnet run --no-build
```

**Expected behavior** — The default template prints Hello, World! Replace Program.cs with Console.WriteLine("Ready"); and repeat only the last command. The old greeting remains because the binary has not changed.

## Production scenario and troubleshooting

A stale release can start cleanly. Compare SDK selection, target framework and the actual deployed assembly before editing source. A framework-dependent deployment needs a compatible runtime on the host.

## Practical assignment

Run dotnet run to see Ready. Remove the semicolon, capture the compiler diagnostic, restore it and explain why no new binary ran. Keep this project for subsequent labs.

## Interview rehearsal and assessment

**Opening question** — Why does a successful build still leave room for failure?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Can I run a compiled app without an SDK?

**Sample answer** — A framework-dependent app needs its matching runtime. A self-contained publish carries runtime components for a chosen target. The SDK is needed to build. The CLR uses metadata and the common type system to interpret types across managed languages. The CLS describes a smaller interoperable surface.

## Reading plan

### 🔴 Mandatory Reading

[Introduction to .NET](https://learn.microsoft.com/en-us/dotnet/core/introduction) · 12 min for selected material

Focus on **Components**. Use the terminology to answer in an interview — Why does a successful build still leave room for failure?

### 🟡 Recommended Reading

[dotnet command](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet) · 10 min for selected material

Focus on **Description**. Connect the reading to this follow-up in an interview — Can I run a compiled app without an SDK?

### 🟢 Advanced and Optional Reading

[Managed execution process](https://learn.microsoft.com/en-us/dotnet/standard/managed-execution-process) · 15 min for selected material

Focus on **Compile CIL to native code**. Use the source to evaluate this design concern in an interview — A stale release can start cleanly.

## Quick revision

- C# is the language.
- The default template prints Hello, World! Replace Program.cs with Console.WriteLine("Ready"); and repeat only the last command.
- A stale release can start cleanly.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson · course entry](../00-Start-Here.md) · [Next Lesson →](../Level-01-CSharp-Fundamentals/Phase-01-Lesson-02-Values-references-and-equality.md)
