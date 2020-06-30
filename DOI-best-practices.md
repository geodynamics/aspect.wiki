This page lists some best practices for generating DOIs with [Zenodo](https://zenodo.org) for code, benchmarks, plugins, prm etc. files that are related to ASPECT. 

The document is based on the [deal.II DOI best practices](https://github.com/dealii/dealii/wiki/Code-DOI-best-practices).

When creating a new entry at [https://zenodo.org](https://zenodo.org):
- Upload  **all** files including code, CMakeLists.txt, prm files, etc.
- Include a ``README.md`` file, which will be prominently displayed on the zenodo page. This allows you to link to other material and provide instructions.
- **Once Published, you cannot add or delete files but you will be able to edit the metadata.** If you need to change files, a new revision will be created (with a different DOI).
- Add it to the [Computational Infrastructure for Geodynamics](https://zenodo.org/communities/geodynamics) community.
- Select _Upload type_ "Software"
- Fill in the required metadata. We strongly recommend providing _Keywords_, _Version_, and _Funding_ source.
- Select a _License_. You probably want "open access" and "LGPL 2.1" (this is necessary if you built on existing ASPECT code)
- Create _Related/alternate identifiers_ for your papers. Add "github.com/geodynamics/aspect" "has this upload as part" if your contribution is also part of ASPECT.  Add the DOI of the specific version of ASPECT your files were used with.
- Remember to credit other _Contributors_ who may have helped with the project.
- If this is a deposit related to a conference, report, journal article, thesis add the appropriate metadata.
