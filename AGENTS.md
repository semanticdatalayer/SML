# Guide for agents

This repo is the SML (Semantic Modeling Language) specification. Example models live in separate repos.

To write or edit SML, read in this order:

1. [sml-models-tutorials-example-small](https://github.com/semanticdatalayer/sml-models-tutorials-example-small): clone it and load every file. It is one working model with each common construct once, and its comments cover mistakes that validation misses.
2. `sml-reference/<object>.md`: the spec. Open the page for the object type you are writing to check property names, types, and allowed values.
3. [sml-models-tutorials-example-full](https://github.com/semanticdatalayer/sml-models-tutorials-example-full) `README.md`: a feature-to-file index for less common features. Find the feature, then open only that file. Do not load the whole folder.

Then run `sml-cli validate <folder>` ([npm](https://www.npmjs.com/package/sml-cli)) on your model. A clean result does not prove that it deploys or returns correct numbers.

If an example and `sml-reference/` disagree, follow `sml-reference/`.
