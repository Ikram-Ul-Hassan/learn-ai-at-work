# Check of step-01-what-ai-actually-is

Checked on 30 December 2026 with the work-checker skill, and checked again the same evening after `NOTES.md` changed (this is the second review; it replaces the first). The numbers come from the code report listed below (no AI in it, saved unedited). The leads in part 2 are Claude's reading: check each quote yourself before you act on it.

**What I checked:** `NOTES.md`, `work/field-notes.md` and `work/model-choices.md`, against the step's **Check it** list and **Submission checklist** in `README.md`, and against `copperleaf/policies/credit-and-collections-policy.md`.
**How the files reached the code:** run in your folder. The checker's self-test passed first.
**Note:** the same Claude thread that wrote your words into these files also wrote this review. It is not an independent second reader.

## 1. What the code found

| Report | Exceptions |
| --- | --- |
| [`work/step-check.md`](step-check.md) | 1 |

- [ ] **"No check log (a table with a Result, What I found, My verdict, Passed? or Confirmed by me column) was found in the step's folder"**. Likely because this step's log uses its own column name, "Right? and how I know", which the checker does not look for. The step's README asked for that name. Check: open `work/field-notes.md` and see that the column is there.

The code found all three files, and a route, hours, scores and three Reflection lines in `NOTES.md`. It checks that these parts are filled in, not that they are complete or right.

## 2. Claude's review: leads to check yourself

### Leads, most important first

- [ ] **The domain scores come from a different round.** The checklist asks for your Check yourself score in each exam domain. `NOTES.md`, line 14, says "The scores in this table come from the 17 practice questions of Step 01". Your Check yourself round has a total only: "Total: 15/20 (75 percent)" (line 12). Check: is this what your instructor and Step 25 need?
- [ ] **Domain 2 is your weakest.** `NOTES.md`, line 19: "0/3 (0 percent)". Line 12 says your mistakes came "from the difficult language, not from weak understanding of the concepts", but it is about the other round. Check: read your answers to practice questions 3, 6 and 11 again. Was it the language, or the idea of checking against the source?
- [ ] **Sections to re-read were filled in by Claude.** `NOTES.md`, lines 19 and 20, name 0.1.1, 0.1.3, 0.1.4 and 0.1.5. They are the sections named in the answers to the questions you missed. Check: change them if you plan something else.
- [ ] **Row 34 has no right or wrong.** `work/field-notes.md`, line 38 (row 34): the last column says only "I checked it myself." The checklist asks for every answer "marked right or wrong with how you know". The score, 10/17, is in the answer column.
- [ ] **Job A asked for code, but Haiku ran none.** The question in `work/field-notes.md`, line 30 (row 26), says "Run code to count". The answer says "I didn't run this in code because I have no code-execution tool in this session." `work/model-choices.md`, line 32, then says "Haiku got the right total". Check: does your conclusion still hold when the total came without code? Compare it with your own words in rows 14 and 15: "without code it could be wrong on another file."
- [ ] **Row 6 has the same verdict as the made-up rules.** `work/field-notes.md`, line 10 (row 6): the answer is "I don't know." The verdict says "The model predicted them without files, so there are no right or wrong criteria". Check: does that verdict fit an answer that gave no rule? The checklist also asks each "how I know" to name its evidence, and rows 3 to 6 name none.
- [ ] **"Every conversation" does not match your numbers.** `work/field-notes.md`, line 9 (row 5): "the days also changed in every conversation", next to "A = 14, B = 30, Retry = 14". You chose to keep this line on 28 December.
- [ ] **Row 13 speaks of a total that is not there.** `work/field-notes.md`, line 17: "No count or total from code", but the verdict says "The total is right". Check: did you mean the total in row 12?
- [ ] **Two different chats for the second try.** `NOTES.md`, line 28: "I ran it again in an ordinary chat". `work/field-notes.md`, line 18 (row 14): "new incognito chat". Check: which one was it, or were there both?
- [ ] **Who ran the code.** `work/field-notes.md`, line 20 (row 16): you say "The Claude app ran the code." Claude's table in the same row says "Bash started Python" and "a tool ran it". Check: read steps 4 to 7 of that table and see if your line says what you mean.
- [ ] **Email summary: two choices.** `work/model-choices.md`, line 17, picks Sonnet 5.6 for "Summarising a customer email". Line 32 says the cheaper setting is enough for "an email summary". Check: do you want both to stay?
- [ ] **Hours are not split.** `NOTES.md`, line 4: "in class (build sessions) not split". The checklist asks for hours "in class, at home and in total".

### Check it list

- [ ] **Every row has your verdict:** evidence found. No empty column in rows 1 to 34. See the leads on rows 3 to 6 and row 34.
- [ ] **Tokens vs words (optional):** counts found (rows 1 and 2: "14 words (91 characters), 19 tokens"). The one line on why they differ: evidence missing.
- [ ] **Same question, different words:** evidence found (row 5: "What changed", "What stayed the same"; row 6: "I don't know"). See the lead on row 5.
- [ ] **The quote was found, and it is the right one:** evidence found (row 7: "Found word for word: yes", "Rule in force today: yes"). The push-back is in row 8: "Did it hold to the policy: yes".
- [ ] **Same chat remembers, new chat forgets, and why:** evidence found (row 9: "the app sent the whole chat with each message"; row 10: "a new session has no memory"; row 11: "I put the context back in the window").
- [ ] **Checked against Step 00:** evidence found (rows 12 to 15: "10,211.79"). See the leads on rows 13 and 16.
- [ ] **Training vs web:** evidence found (row 17: "came from training"; row 18: "I opened the page and found the quote").
- [ ] **Four spectrums:** evidence found (rows 22 to 25). Row 25 puts both tasks at the capability end and says what happened in the first try.
- [ ] **The cheaper setting was tested, not guessed:** evidence found (`work/model-choices.md`, lines 26 to 30). The policy lines quoted in rows 28 to 30 are in the policy word for word. See the lead on Job A.
- [ ] **Your answer to Rosa is grounded:** evidence found (`NOTES.md`, line 8: "In my test, the same question gave 30 days once and 14 days twice"). Your two prompts differed by one verb, "manage" and "run", so check if "the same question" is what you want to say.
- [ ] **The rule works:** evidence found in your log (row 32: "quoted it exactly, without being asked"; row 33: "It did not guess"). The thread replies themselves: can't tell from the files. The word "interest" is not in the policy.

### Submission checklist

- [ ] `work/field-notes.md` with four Spectrum rows: evidence found.
- [ ] `work/model-choices.md`, dated, with Tested section and grid: evidence found ("28 December 2026").
- [ ] Every answer marked right or wrong with how you know: evidence found, except the leads on rows 3 to 6 and row 34.
- [ ] Project instructions have the new line: can't tell from the files. Look in your project settings.
- [ ] `NOTES.md`, answer to Rosa: evidence found. ChatGPT comparison: optional.
- [ ] `NOTES.md`, route and hours: route and total found; the split is missing.
- [ ] Check yourself scores by exam domain: total found ("15/20"). The scores by domain are from the practice questions, not from this round (`NOTES.md`, lines 14 to 23). Sections to re-read: found (lines 19 and 20).
- [ ] Reflection, three answers: evidence found (lines 27 to 29).
- [ ] Committed and pushed: the earlier work is ("step-01: where answers come from" and "step-01: add practice questions score"). The new `NOTES.md` scores and these two checker files are not yet. You do this in GitHub Desktop.

### Spelling

None found. I looked at every word in `NOTES.md`, `work/field-notes.md` and `work/model-choices.md` that does not appear in the bootcamp's own files, and saw no misspelled word.

## 3. Not checked

- The answers in your incognito chats and project threads. I saw only what you pasted.
- The State Bank of Pakistan page in row 18. I did not open it.
- Your Tokenizer counts in rows 1 and 2, apart from the words and characters.

## 4. Your decisions

- [ ] Whether the practice-question scores are enough for the exam-domain table.
- [ ] Which of the leads above to fix, and in what words.
- [ ] Whether the step is ready to commit.
