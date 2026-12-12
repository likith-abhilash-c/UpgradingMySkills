[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-03-Lesson-02-Nullability-and-failure-contracts.md) · [Next Lesson →](../Level-01-CSharp-Fundamentals/Phase-04-Lesson-02-Project-1-Order-quote-CLI.md)

# 07 · Files disposal and JSON

**Level 01 / Phase 04 / Lesson 01** · ⬜ Not Started

| Study plan | Details |
|---|---|
| Prerequisite | Nullability and failure contracts |
| Time including practice | 2 hours |
| Difficulty | Beginner |
| Interview importance | High |

## Learning objective

**What survives a restart?** Work toward answering with a concrete example and a test that supports your explanation.

## Mental model

A stream moves bytes. A text writer encodes characters. JSON describes data independently of object identity. System.Text.Json maps supported public properties to JSON members. File lifetime and data validity are separate concerns.

## How it works

Serialize a snapshot → write text → close the file → read into a fresh value → validate. using lowers to cleanup through a finally path for disposable resources.


## Prediction and implementation

Replace Program.cs in a fresh console project and run dotnet run. Predict the outcome before reading the explanation.

```csharp
using System.Text.Json;
var path = Path.Combine(Path.GetTempPath(), Path.GetRandomFileName());
File.WriteAllText(path, JsonSerializer.Serialize(new[] {2,3}));
var rows = JsonSerializer.Deserialize<int[]>(File.ReadAllText(path));
Console.WriteLine(rows?.Length);
File.Delete(path);
```

**Expected behavior** — 2. The deserialized array has its own identity. A JSON null can deserialize to a null reference. Invalid syntax can throw JsonException.

## Production scenario and troubleshooting

Overwriting the only snapshot may leave a partial document after a crash. Write a separate temporary file, validate it and use a suitable same-volume replacement operation. Keep user-controlled paths outside this exercise.

## Practical assignment

Round-trip an empty array, null and broken JSON. Return distinct messages for empty, missing and corrupt data. Put cleanup in finally and retain the last valid snapshot.

## Interview rehearsal and assessment

**Opening question** — What survives a restart?

- **30 seconds** — Use the mental model above as the sample answer. Rephrase its first sentence, then give one consequence for the example.
- **2 minutes** — Use the full mental model and execution sequence above as your worked answer. Trace each change in the example and finish by explaining the predicted result.
- **5 minutes** — Add the production scenario, the follow-up answer below and a demonstration of your assignment. Close with the evidence you obtained and the limit of what it proves.

**Interviewer follow-up** — Can a file be valid JSON and still be a bad order?

**Sample answer** — Yes. Syntax checks and type binding do not enforce positive quantities or prove ownership. Validate the entire record before allowing side effects.

## Reading plan

### 🔴 Mandatory Reading

[How to write .NET objects as JSON (serialize)](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/how-to) · 12 min for selected material

Focus on **Serialize to formatted JSON**. Use the terminology to answer in an interview — What survives a restart?

### 🟡 Recommended Reading

[How to read JSON as .NET objects (deserialize)](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/deserialization) · 10 min for selected material

Focus on **Deserialization behavior**. Connect the reading to this follow-up in an interview — Can a file be valid JSON and still be a bad order?

### 🟢 Advanced and Optional Reading

[using statement - ensure the correct use of disposable objects](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/using) · 15 min for selected material

Focus on **The opening using statement and declaration examples**. Use the source to evaluate this design concern in an interview — Overwriting the only snapshot may leave a partial document after a crash.

## Quick revision

- A stream moves bytes.
- 2.
- Overwriting the only snapshot may leave a partial document after a crash.

## Completion and personal notes

- [ ] Explain the opening question without notes.
- [ ] Check the example and explain the observed behavior.
- [ ] Complete the assignment and save evidence.
- [ ] Answer the follow-up and identify any remaining gap.

When revisiting this topic, record the input that surprised you, your original prediction and the corrected rule. Label evidence as a lab result or personal work experience.

[Master Index](../00-Start-Here.md) · [Level Guide](00-Level-Guide.md) · [← Previous Lesson](../Level-01-CSharp-Fundamentals/Phase-03-Lesson-02-Nullability-and-failure-contracts.md) · [Next Lesson →](../Level-01-CSharp-Fundamentals/Phase-04-Lesson-02-Project-1-Order-quote-CLI.md)
