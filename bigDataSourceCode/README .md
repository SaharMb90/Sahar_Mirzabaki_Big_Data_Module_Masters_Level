# Patient Data Anonymisation with Java and Regular Expressions

MSc Advanced Computer Science, Liverpool Hope University
Module: Big Data & Cloud Computing (CMM017), 2024

This project is a Java tool that removes personal information from free-text clinical notes. It finds patient names, ages and home addresses with regular expressions and replaces each one with a coded identifier. A separate mapping file links each identifier back to the original value. The cleaned notes can then be shared or analysed without exposing who the patients are. The tool was developed locally and then tested on a Microsoft Azure virtual machine.

## Why it matters

Clinical notes are useful for research, but they contain information that identifies people directly. Regulations such as GDPR, the UK Data Protection Act 2018 and HIPAA require this information to be removed or protected before the data is reused. The coursework report (`big data coursework.pdf`) reviews these frameworks, the ethical principles behind them, and risks such as linkage attacks, where "anonymous" records are re-identified by joining them with outside data.

## How it works

`PDataAnonymizer.java` reads `PatientNotes.txt` line by line and runs four steps:

1. **Names.** A pattern finds a title (Mr, Ms, Mrs, Dr) followed by a first name and an optional surname, including possessive forms such as "William's".
2. **Addresses.** A pattern finds a street number, street name, city and two-letter state code, e.g. `321 Elm Street, Chicago, IL`.
3. **Ages.** A pattern finds phrases such as `55-year-old` and `aged 40`.
4. **Later mentions of first names.** When a note refers to a patient again by first name only ("Sarah, a former smoker…"), the same identifier is reused, so references to one patient stay linked.

Each match is replaced with a pseudonym whose prefix shows its type and whose number is unique:

| Prefix | Meaning | Example |
|---|---|---|
| `1.` | name | `1.4` |
| `2.` | address | `2.5` |
| `3.` | age | `3.6` |

This is **pseudonymisation**: the data can be re-identified, but only with the mapping file, which can be stored separately under stricter access control.

### Example

Input:

> Ms. Sarah Evans, a 55-year-old female resident of 321 Elm Street, Chicago, IL, presented with mild chest discomfort… Sarah, a former smoker of 15 years…

Output:

> 1.1, a 3.3 female resident of 2.2 presented with mild chest discomfort… 1.1, a former smoker of 15 years…

The medical content is kept, and only the identifying details are replaced.

## Files

| File | Description |
|---|---|
| `bigDataSourceCode/PDataAnonymizer.java` | Main program: detects and replaces names, addresses and ages |
| `bigDataSourceCode/testingAnonymization.java` | Validation step: scans the output for any remaining identifying patterns |
| `bigDataSourceCode/PatientNotes.txt` | Input: 19 synthetic patient notes (fictional people) |
| `bigDataSourceCode/AnonymizedPNotes.txt` | Output: the anonymised notes |
| `bigDataSourceCode/MappingDocument.txt` | Output: identifier → original value (75 entries) |
| `bigDataSourceCode/big data coursework.pdf` | Coursework report: legal and ethical background, method, Azure deployment |

## Running it

Requires Java 8 or later.

```bash
cd bigDataSourceCode
javac PDataAnonymizer.java testingAnonymization.java
java PDataAnonymizer        # writes AnonymizedPNotes.txt and MappingDocument.txt
java testingAnonymization   # checks the output for remaining identifiers
```

## Cloud deployment

To show how the approach would run on cloud infrastructure, the program and the input file were created on a Microsoft Azure Linux VM with `nano`, then compiled and run there. This produced the same two output files. Screenshots are in the report.

## Limitations and next steps

- The patterns are tuned to the format of these notes. Names without a title, other address formats, dates, phone numbers and hospital IDs are not detected yet.
- In `testingAnonymization.java` the validation patterns are escaped twice (`\\\\b` rather than `\\b`), so they look for literal backslashes and the check always passes. With single escaping, the validation would actually test the output.
- The `Pattern` objects are compiled inside the loop. Compiling them once would be faster for large files.
- A natural extension is to combine the rule-based patterns with a named-entity-recognition model, and to measure precision and recall against hand-labelled notes.

## Author

Sahar Mirzabaki · [LinkedIn](https://www.linkedin.com/in/sahar-mirzabaki) · [GitHub](https://github.com/SaharMb90)
