# IDMIL bibliography

> **Notice (December 2026): read this first**
>
> - The lab's references now live in **one file: [`idmil.bib`](idmil.bib)** on the `main` branch.
> - The file was renamed from `reference_2024.bib` to `idmil.bib` on `main` on 21 March 2024. The curated copy on the `new-references` branch kept the old name until this consolidation (December 2026).
> - `idmil.bib` now has the content and citation keys of `reference_2024.bib`. The March 2024 version of `idmil.bib` used different keys (for example `schnell_introducing_2002` instead of `schnell2002introducing`).
> - For NIME 2027, the plan is to tag a snapshot of `idmil.bib` at the submission and camera-ready milestones, so each paper can point to the exact version it was written with.
> - **Use `idmil.bib` from now on.** `reference_2024.bib` is no longer updated.
> - To link it in Overleaf (New file, then From External URL), use: `https://raw.githubusercontent.com/IDMIL/IDMIL_bib/main/idmil.bib`
> - If you need the exact old file, it is kept at the tag `pre-consolidation-new-references`.

## Interim rules (until the workflow is reworked)

1. `idmil.bib` is the only bibliography file. Do not add new entries to `new_references.bib`; it is being retired.
2. Nobody commits directly to `main`. Every change goes through a pull request, approved by someone who currently works in the lab.
3. Follow the rubric below for citation keys, `@string` names and entry format.

### How to propose a change (VS Code for the Web)

- **Step 1**: Open this repository's page on GitHub (the `main` branch).
- **Step 2**: Press the "." (dot) key on your keyboard to open Visual Studio Code for the Web.
- **Step 3**: Edit `idmil.bib`, adding or editing your references in the formats explained in the rubric below.
- **Step 4**: Click the "Source Control" icon ![source control icon](/img/source-control-icon.png) on the left tool bar.
- **Step 5**: Write a short message explaining your changes and click "Commit & Push". Do not commit directly to `main`: when VS Code asks, choose to **create a new branch**.
![Commit and push on Visual Studio Code for the Web](/img/commit.png)
- **Step 6**: Open a pull request from your new branch into `main` and ask someone currently in the lab to review it.

The `thesis_bibs/` folder holds the bibliography file used by each lab thesis. It is kept as it is.

---

# Rubric for IDMIL Bibliography Formation:

**We have the new [IDMIL bib bot](https://chatgpt.com/g/g-kXkMsUgjT-idmil-bib-bot). Try it and let us know its errors!** 

## 1. Adding New Conference or Journal Names:

- **Step 1**: Identify the official full name of the new conference or journal.
- **Step 2**: Use an abbreviation (acronym) for the conference or journal name. Use uppercase letters and ensure that it is short, memorable, and as close to the commonly used acronym as possible.
- **Step 3**: Add the new conference or journal to the BibTeX file using the `@string` directive. Format the entry to match the existing examples:
  - Use `@string{ACRONYM = "Full Name of the Conference or Journal"}`.
  - Ensure that the full name of conference proceedings starts with "Proceedings of the" for consistency.
  - For journals, use curly braces `{}` if the title has special formatting needs; otherwise, use quotation marks `""`.
- **Step 4**: Place the new `@string` entry in the appropriate category.

## Example:
```bibtex
@string{ACRONYM = "New Example Conference"}

@string{ICAD = "International Conference of Auditory Displays"}

```

## 2. Adding New References:

- **Step 1**: Determine the type of reference you are adding (e.g., conference paper, journal article). Use `@inproceedings` for conference papers and `@article` for journal articles.
- **Step 2**: Construct the citation key for the new reference. Use the format "lastNameYearKeyword":
  - "lastName" is the last name of the first author.
  - "Year" is the four-digit publication year.
  - "Keyword" is a short, descriptive keyword from the title.
- **Step 3**: Fill in the reference details following the BibTeX format:
  - Use commas to separate each field within an entry.
  - Wrap the title of the work in double braces `{{}}` to preserve the case of the title.
  - List all authors in the format "Last, First and Last, First", using "and" between authors.
  - Specify the `booktitle` or `journal` field using the acronym defined by the `@string` directive.
  - Include page numbers, volume, number, and other relevant details as applicable.
- **Step 4**: Ensure that the reference adheres to formatting conventions, including the use of braces and quotation marks.
- **Step 5**: Place the new reference in the bibliography file, keeping the references within each category in alphabetical order based on the citation key.

## Example:
```bibtex
@inproceedings{naef2006vr,
	title        = {{A VR Interface for Collaborative 3D Audio Performance}},
	author       = {Naef, Martin and Collicott, Daniel},
	booktitle    = NIME,
	pages        = {57--60}
	year         = 2006
}
@article{waters2021entanglements,
	 title = {{The entanglements which make instruments musical: Rediscovering sociality}},
	 author = { Waters, Simon },
	 journal = JNMR,
	 volume = { 50 },
	 number = { 2 },
	 pages = { 133--146 },
	 year = { 2021 }
}

@book{calegario2019springer,
	 title = {{Designing Digital Musical Instruments Using Probatio: A Physical Prototyping Toolkit }},
	 author = { Calegario, Filipe },
	 publisher = { Springer Cham },
	 address = { Cham, Switzerland },
	 year = { 2019 }
}
@incollection{hardjowirogo2017instrumentality,
	 title = {{ Instrumentality. On the Construction of Instrumental Identity }},
	 author = { Hardjowirogo, Sarah-Indriyati },
	 booktitle = { Musical Instruments in the 21st Century: Identities, Configurations, Practices },
	 pages = { 9-24 },
	 publisher = { Springer },
	 address = { Singapore },
	 year = { 2017 }
}
@phdthesis{adnan2013thesis,
  title = {{Working Through: Characterising and Evaluating Skill with Digital Musical Interactions}},
  author = {Marquez-Borbon, Adnan},
  school = {Queen's University Belfast},
  address = { Belfast, Northern Ireland },
  year = {2013},
} # Add type = {{PhD Dissertation}}, if you don't want it to appear as a "PhD Thesis" 

```

## General Guidelines:

- **Consistency**: Ensure that all entries in the bibliography file follow the same formatting and naming conventions.
- **Review and Validation**: Regularly review the bibliography for errors, duplications, or inconsistencies. Use a BibTeX validator to assist in finding and fixing issues.
- **Documentation**: Provide clear documentation and examples within the lab's guidelines to help new members understand how to correctly add references.
- **Updates**: Keep the bibliography file up-to-date by adding new references as they are used in lab publications or reports, and by updating existing references if errors are found.
