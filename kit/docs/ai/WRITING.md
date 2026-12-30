# Writing rules for agents (ASD-STE100)

Use these rules when you write text that a person or an agent must act on.
The rules come from ASD-STE100 Simplified Technical English (STE), a controlled language for
technical documentation. This file is a short adaptation of the rules. It is not the standard, and
text that obeys it is not certified STE.

## Where the rules apply

| Text | Level |
|---|---|
| Agent instructions (`CLAUDE.md`, skills, prompts, subagent tasks) | Strict |
| Issues, acceptance criteria, questions to the human, error messages | Strict |
| Commit messages, issue comments, run reports | Strict |
| READMEs, explanations, design discussion | Relaxed: approximately 80 % of the rules |

The rules do not apply to code, identifiers, commands, file paths, quoted output or legal text.
Copy these exactly. Write in the language of the project. For other languages than English, use the
sentence rules only.

## Sentences

1. Write a maximum of 20 words in an instruction.
2. Write a maximum of 25 words in a descriptive sentence.
3. Give one instruction in each sentence.
4. Start an instruction with the verb in the imperative: "Run the check."
5. Put the condition before the instruction: "If the check fails, stop."
6. Use the active voice. Name the agent of the action.
7. Use the simple tenses: present, past and future.
8. Do not remove articles ("the", "a") to make a sentence shorter.
9. Do not use semicolons or contractions.
10. Write one topic in each paragraph, with a maximum of six sentences.
11. Use a numbered list for steps in sequence. Use a bulleted list for items without sequence.

## Words

1. Use one word for one meaning. Use the same word for the same thing each time.
2. Use the simple word: "use", not "utilize". "Start", not "initiate".
3. Use "must" for an obligation. Do not use "should".
4. Use "can" for a possibility or a permission. Do not use "may" or "might".
5. Keep a maximum of three nouns in a row.
6. Keep the technical names of the project (branch, label, hook, merge). Do not replace them.
7. Delete words that give no information ("basically", "simply", "very").

## Meaning comes first

- Do not remove a fact, a condition, a limit or a warning to obey a rule.
- Keep real uncertainty. Write "The cause can be a timeout", not "The cause is a timeout".
- Put a warning before the step to which it applies. Start it with the command or the condition.
- A correct long sentence is better than a short sentence that changes the meaning.

## Check before you send

1. Find the long sentences and divide them.
2. Find "should", "may", "might", ";" and passive verbs.
3. Read the text again and compare the facts with your source.

The official standard is free on request from <https://www.asd-ste100.org>. ASD owns its copyright.
Do not copy the standard or its dictionary into a repository.
