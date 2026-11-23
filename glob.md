## Glob

Glob patterns are shorthand rules used to find files or directories using wildcard characters.

### Core Wildcards

- `*` (Asterisk) - Matches any number of characters except slashes. `*.txt` matches `notes.txt` and `report.txt`.

- `?` (Question Mark) - Matches exactly one character. `image?.png` matches `image1.png` and `imageA.png`.

- `**` (Globstar) - Matches any number of directories and files recursively. `**/*.js` matches `app.js`, `src/app.js`, and `src/components/nav.js`.

### Character Sets and Ranges

- `[abc]` (Set) - Matches any single character inside the brackets. `file[123].log` matches `file1.log` and `file2.log`.

- `[a-z]` (Range) - Matches any single character in a specified range. `doc_[A-Z].pdf` matches `doc_A.pdf` and `doc_B.pdf`.

- `[!abc]` or `[^abc]` (Exclusion) - Matches any character not listed. `run.[!exe]` matches `run.sh` but not `run.exe`

### Advanced Matching

- `{png,jpg}` (Expansion): Matches any of the comma-separated options. `avatar.{png,jpg,gif}` matches `avatar.png`, `avatar.jpg`, and `avatar.gif`.


#### Examples

| Pattern                 | Description                                                  |
| ----------------------- | ------------------------------------------------------------ |
| `src/**/*.css`          | Every CSS file inside the src folder and its subfolders.     |
| `page-?.md`             | Matches `page-1.md`, `page-a.md`                             |
| `config/*.{json,yaml} ` | Any JSON or YAML configuration file in the config directory. |
