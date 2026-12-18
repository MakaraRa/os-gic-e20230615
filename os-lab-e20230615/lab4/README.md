# Lab 4 — Redirection and Pipelines: Individual Report

- **Name :&#x20;**&#x52;a Makara
- **student ID:**  e20230615
- **Personal status and other word:** ready / pass

## Commands I Used

| Stage                             | My command                                                                 | Input received              | Output produced                  |
| --------------------------------- | -------------------------------------------------------------------------- | --------------------------- | -------------------------------- |
| Select exact first field          | `grep '^ready,' data/events.csv \| tee evidence/selected.txt`              | Original CSV                | Three matching rows              |
| Extract field 2                   | `grep '^ready,' data/events.csv \| cut -d, -f2 \| tee evidence/fields.txt` | Matching rows               | 6, 9, 8                          |
| Count selected records            | `grep '^ready,' data/events.csv \| wc -l > evidence/normal.txt`            | Matching rows               | Record count: 3                  |
| Save stdout and stderr separately | `cat data/missing.csv > evidence/stdout.txt 2> evidence/stderr.txt`        | Missing file                | Empty stdout and error on stderr |
| Save exit status immediately      | `echo $? > evidence/status.txt`                                            | Previous cat command status | Nonzero exit status              |

## What My Tests Show

| Test                              | Expected                                           | Observed  | Mistake it would catch                                    |
| --------------------------------- | -------------------------------------------------- | --------- | --------------------------------------------------------- |
| Original records                  | 3 exact matches                                    | 3         | Incorrect matching                                        |
| No match                          | 0 records                                          | 0         | Treating no match as a missing file                       |
| One added match plus a look-alike | 4 records                                          | 4         | Prefix matching or counting quantities instead of records |
| Missing input                     | Empty stdout, diagnostic on stderr, nonzero status | Confirmed | Incorrect stream redirection or losing the exit status    |

## Explain the Commands

1. **Why does the comma in `grep '^WORD,'` matter?**

   The comma ensures that grep matches the exact first field. It excludes look-alike values such as `ready-late`.

2. **Why does `wc -l` count records here, rather than add quantities?**

   `wc -l` counts the number of matching lines, not the numeric values in the second column.

3. **Where did you use `>>`, and what would `>` do instead?**

   I used `>>` when appending the second result to `evidence/edge.txt`. Using `>` would overwrite the previous result.

4. **What does `tee` do that `>` alone does not?**

   `tee` displays output in the terminal while saving it to a file. `>` only redirects output to a file.

5. **Why must `echo $?` immediately follow the command being checked?**

   Because `$?` stores the exit status of the most recently executed command. Another command could overwrite it.

6. **Why can `cat missing-file | wc -l` report pipeline status 0?**

   Because `cat` fails, but `wc -l` successfully processes the empty input. By default, the pipeline reports the exit status of its last command.

## Limits and Evidence

These commands assume simple comma-separated text without quoted commas. The saved results describe this particular run and do not prove that every future input will work.

Evidence files and checkpoint results are included in the submission.

## Optional Work / AI Note

- **Plus:** A grep command with no matching records returns exit status 1, which is different from a missing-file error.
- **Challenge:** I used `2>&1` before the pipe to send both stdout and stderr into `tee`, allowing both streams to be displayed and saved in `evidence/challenge.txt`.
