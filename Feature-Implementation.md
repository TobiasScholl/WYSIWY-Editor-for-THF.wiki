## General considerations
* Text substitution during typing (e.g. \forall<space> becomes ∀)
* Synchronization of pure THF and user-readable representation during editing one or the other
* Partial parsing during typing
* How to change the color of characters in the text field?
* How to map the parse tree to the words in the text field and vice versa?

## Implement

### Menu File
* Open File
* Save File
* Exit (what happens here)

### Menu Edit
* Find/Replace

### Menu Prover
* Run

### Menu Help
* About

### Editor
* Synchronize THF and WYS areas
  + Start out with one by one character replacement e.g. [ becomes space or => becomes space arrow etc.
* Parsing
  + Map nodes to position in THF area

    Nodes have fields for line, position in line, start and end position which is filled by parser.DefaultTreeListener. Counting starts with 0, end positions are included, new lines are counted

* Syntax highlighting
  + Use Parse tree, not pattern matching

* THF sentence selection
  + Checkbox near line numbering
  + Therefore customize class LineNumberFactory

### Sidekick left
* File browser
  + Only for the current working directory
* Structural view of the problem. List the following:
 + Axioms
 + Conjectures
 + Definitions
 + Types

### Prover
* Integrate Leo2
* Integrate Leo3
* Integrate Nitpick
* Integrate Satallax
* TPTP remote prover access