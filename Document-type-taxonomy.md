See also [[Kinds of pages]]

Notes:
- the omission of a document type never implies inclusion in another category (and vice-versa)
  - eg. omitting "idtPrimary" does not imply "idtBornDigital"
- unless stated otherwise, types can be mixed and matched in any combination (they are non-exclusive)
  - eg. "idtPrimary" and "idtParatext" could be applicable to the same document
----

Document Types
- idtBornDigital = not based on a primary source document (do not combine with "idtPrimary")
- idtPeerReviewed = has undergone peer review
- idtPrimary = digital edition of a primary source document  (do not combine with "idtBornDigital")
  - idtPrimaryModern = modernized version
  - idtPrimarySelections = we haven't digitized the entire work
  - idtPrimaryAnthology = collection of multiple primary sources
  - idtPrimaryPlay = is dramatic prose or verse (do not combine with "idtPrimaryPoem")
  - idtPrimaryPoem = is poetry (do not apply to documents containing incidental poetry, plays that use "poetic" metric structure, or anything categorized as "idtPrimaryPlay")
  - idtPrimaryFiction = is fiction
- idtAbout = describes the ISE project
  - idtAboutOrg = about the non-profit organization, teams, boards, etc
  - idtAboutLegal = copyright, privacy policy, etc
  - idtAboutAcknowlege = group acknowlegements (eg. sponsors, Friends, related orgs)
- idtLanding = orientation page, leading to other documents
- idtDocumentation (do not combine with "idtParatext")
  - idtDocumentationHelp = for website users
  - idtDocumentationEncoding = about data encoding
  - idtDocumentationTechnical = about the ISE software platform
- idtPerson = describes a person
  - idtPersonHistorical = who wrote/edited source materials
  - idtPersonContributor = who has contributed to the project
- idtParatext = added to the project to support a idtPrimary document (do not combine with "idtDocumentation")
  - idtParatextBibl = bibliography
  - idtParatextCharacters = list of characters
  - idtParatextContextual = contextual introductory material (eg "textual history", "critical survey")
  - idtParatextNotes = "level 3" notes
  - idtParatextGloss = glossary
  - idtParatextChronology = primary a list of dates and/or times
- idtPublication = a facsimile "publication"
- idtFacsimile = a facsimile "copy"
- idtEdition = an ISE/DRE/QME edition
- idtWork = conceptual ideal of a text
- idtApparatus = stand-off file used to augment another document

- idtGen = doesn't correspond to a TEI source file (added by code to generated documents)
  - idtGenSub = subset of a document
    - idtGenSubFacsimile = single page image of a facimile
    - idtGenSubText = portion of a primary or paratextual document
  - idtGenList = lists of things
