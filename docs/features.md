# What piigrep can do

piigrep looks through files for personal information, like `grep -r` does for text. Everything runs on your
machine. This page shows what you can do with it. All the data in the pictures is made up.

![Searching a CSV file and a file with full-width digits, then asking the on-device model about a memo](images/demo.gif)

- [Search a folder and see each find as path:line:kind:value](#search-a-folder-and-see-each-find-as-pathlinekindvalue)
- [Fewer false alarms: check digits and longer IDs](#fewer-false-alarms-check-digits-and-longer-ids)
- [Full-width digits and Shift_JIS files](#full-width-digits-and-shift_jis-files)
- [.env files and ignored files are searched too](#env-files-and-ignored-files-are-searched-too)
- [Find names, addresses and birthdays with the model on the Mac](#find-names-addresses-and-birthdays-with-the-model-on-the-mac)
- [Look only for some kinds, or only in some files](#look-only-for-some-kinds-or-only-in-some-files)
- [JSON or TSV output for scripts](#json-or-tsv-output-for-scripts)
- [Read from a pipe and check the exit status](#read-from-a-pipe-and-check-the-exit-status)

## Search a folder and see each find as path:line:kind:value

![piigrep lists email addresses, phone numbers, postal codes, a card number and a My Number found in a folder](images/scan.png)

Give piigrep a folder (or several files) and it reports every piece of personal information it finds, one per line:
the file, the line number, the kind and the value. Without a path it searches the current directory.

With patterns, it finds email addresses, Japanese phone numbers, postal codes, My Numbers (マイナンバー) and credit
card numbers. The patterns are for Japanese formats; other countries' ID numbers are not looked for.

## Fewer false alarms: check digits and longer IDs

![orders.log has two card numbers and three 12-digit numbers, but piigrep reports only the valid card number and the valid My Number](images/check-digits.png)

A 12-digit number is reported as a My Number only when its check digit is right, and a card number only when it
passes the Luhn check. A number that is part of a longer ID (such as a tracking number) is not reported.

Some numbers are left out on purpose: landline numbers written without separators (`0312345678`), postal codes
with neither a hyphen nor `〒` (`1000005`), and toll-free numbers (`0120-123-456`), which belong to businesses.

## Full-width digits and Shift_JIS files

![A phone number and a postal code written in full-width digits are found, and an email address in a Shift_JIS file](images/full-width.png)

Numbers written in full-width digits (`０９０ー１２３４ー５６７８`) are found, and the value is shown as it is
written, so you can search for it in the file. Files are read as UTF-8, as Shift_JIS when they are not UTF-8, or as
UTF-16 when they start with a BOM. Binary files are skipped.

## .env files and ignored files are searched too

![.gitignore lists *.log, but piigrep -l still lists .env and orders.log](images/hidden-files.png)

`.env` files, exports and database dumps are where personal information tends to sit, and they are often hidden or
listed in `.gitignore`. So, unlike ripgrep, piigrep searches hidden files and ignored files by default.
`--gitignore` makes it skip what `.gitignore` lists.

`.git`, `node_modules`, `.venv`, `venv`, `__pycache__`, `.next`, `.cache`, `dist` and `build` are skipped
(`--no-default-excludes` searches them too), and so are files over 50 MB (`--max-filesize`).

## Find names, addresses and birthdays with the model on the Mac

![piigrep --fm-only finds a name, an address and a birthday in a Japanese memo](images/on-device-model.png)

No pattern can find a name or an address. With `--fm`, piigrep also asks Apple's on-device model (the `fm` command)
for names, addresses and birthdays. The model runs on the Mac, and nothing is sent anywhere. It is off by default.

```sh
piigrep --fm ~/notes                # patterns and the model
piigrep --fm --fm-unmatched ~/notes # the model only where the patterns found nothing
piigrep --fm-only memo.txt          # the model alone
```

It needs macOS 27 or later with Apple Intelligence turned on. It is slow (about 4 seconds for each 2,000
characters), and it is a small model, so it misses some names and addresses. A part of a file the model could not
check is counted, and piigrep exits with 2 (`-v` lists those lines).

## Look only for some kinds, or only in some files

![piigrep -k email -g '*.csv' -g '!old/**' lists only the email addresses in CSV files outside old/](images/narrow.png)

`-k` picks the kinds to report (`email`, `phone`, `postal_code`, `my_number`, `credit_card`, and with `--fm` also
`name`, `address`, `birthday`). `-g` searches only the files that match a glob, or skips them with a leading `!`.
`-l` prints only the names of the files where something was found.

## JSON or TSV output for scripts

![piigrep --format json prints one JSON object per find with the path, line, kind, value and source](images/json.png)

`--format json` prints one JSON object per line, and `--format tsv` prints a table with a header row. Each find
says whether it came from a pattern or from the model.

## Read from a pipe and check the exit status

![Piping text with an email address gives exit 0; piping text with nothing personal gives exit 1](images/stdin-exit.png)

`-` reads standard input, so you can check the output of another command (`cat dump.sql | piigrep -`). Like grep,
piigrep exits with 0 when it found something, 1 when it found nothing, and 2 on an error. A CI job or a Git hook can
stop when personal information turns up.
