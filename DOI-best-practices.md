This page lists some best practices for generating DOIs at https://zenodo.org to code/benchmarks/plugins/prm files that are related to ASPECT. The document is based on the [deal.II DOI best practices](https://github.com/dealii/dealii/wiki/Code-DOI-best-practices).

- Create a new entry at https://zenodo.org and make sure you include all .prm files, code, CMakeLists.txt, etc.
- You can include a ``README.md`` file, which will be prominently displayed in the citation. This allows you to link to other material and provide instructions and additional citations. It is recommended to have a short "what is this" section.
- Select type "Software" and provide keywords, description, etc.
- Add it to the [Computational Infrastructure for Geodynamics community](https://zenodo.org/communities/geodynamics).
- You probably want "open access" and "LGPL 2.1" (this is necessary if you built on existing ASPECT code)
- Create "related identifiers" for your papers, and add "github.com/geodynamics/aspect" "has this upload as part" if your contribution is also part of ASPECT
