# Software and languages we'll use
- for data
  - TEI
- for code
  - ODD
  - XSLT
  - Schematron
  - XQuery
- for the web
  > We will target the latest major version of major browsers
  - XHTML5
  - CSS
  - Javascript
- Oxygen
  > We'll assume all data is edited in Oxygen so that we have a consistent platform for editor tooling
- eXist-db (as an *optional* run-time component)
- Node.js (but only for off-the-shelf tools?)
- Ant (with Javascript scripting)

Notable exclusions:
 - Java - other than off-the-shelf software. We want to avoid writing any of our own Java code if possible!
 - RelaxNG - we shouldn't need to ever write RNG directly; always generate it from ODD.
 - Shell scripting - use Ant instead.


# Source control + file organization
- Legacy ("ISE-2") data and translation code should be kept in the old Subversion repo
- documentation goes with what it's documenting
  - document inline when possible
  - use README.md when not
- Code for running schema checks and building the website (or archives, etc) goes in git
  - but using schemas from Subversion! (see below)
- Website code (JS, CSS) also goes in git
- Everything else is kept in the new Subversion repo, including
  - ODDs and Schematron
  - taxonomies
  - texts (including incomplete translations from IML)
  - paratext (aka "introductory and supplementary materials")
  - "database" content
  - "about" content
  - procedural guidelines (eg. "how to make an edition")
  - generated schemas (RNG, Schematron)
  - code for building schemas
- other than schemas, generated files should generally be excluded from source control
  > We can generate them as needed, or fetch pre-built artifacts from Jenkins

## Git etiquette
- Always commit your own changes under your own name
  > The ISE has a history of using shared accounts...
- Don't bother forking for now
- Push directly to the `develop` branch, even if your code isn't functional yet
  > Build status doesn't mean much yet, since we haven't finished building our tooling!
- Reserve the `master` branch for releases
  > We'll eventually want to organize things like git-flow
- Use [conventional commit message formatting](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
- If a commit is relevant to an issue, mention it with `#99` syntax
  > If a commit resolves an issue, you can even [close it with the commit message](https://help.github.com/articles/closing-issues-via-commit-messages/)

## Subversion etiquette
- Encourage editors to commit their own changes
  - if you must commit something for someone else, make sure you mention their name in your commit message
- Structure the repository to minimize the amount of data editors need to check out
  - but, remember that Subversion supports [sparse checkouts](http://svnbook.red-bean.com/en/1.7/svn-book.html#svn.advanced.sparsedirs)!


# Issues, Tickets, Tasks
- Use GitHub issues for tasks/problems related to code in git
- Use Asana for tasks/problems related to TEI data
- Use Asana for anythi(En)coding standardsng that involves Janelle
- Proactively create GitHub issues for code-related tasks that come up in Asana
- If tasks in GitHub/Asana are related, mention the related IDs in their descriptions


# Documentation
- Document everything!
  - Build requirements / processes - on GitHub wiki
  - Implementation details - inline in code
  - APIs - inline in code
  - editorial processes and ISE-specific design decisions
    - briefly in README.md's in Subversion
    - longer-form in `Documentation.ise3` space in XWiki
  - To-do's - in GitHub issues and/or Asana
  - Platform design decisions (like this document!) - in GitHub wiki
- Builds should fail if code documentation is missing
- Publish documentation generated from ODD to GitHub pages
  - and mirror it on the ISE
- Only put "meta-documentation" (like this) on GitHub wiki
- Otherwise, documentation should be:
   - in ODD
   - in code annotations
   - in stand-alone TEI
   - in README.md

## XSLT
- Use [Oxygen documentation elements](https://www.oxygenxml.com/ns/doc/xsl/)
- Document the stylesheet itself (eg `<xs:doc scope="stylesheet"/>`), including:
  - a `<xd:desc/>` that includes
    - expected input, or an explicit statement that the stylesheet is not intended to be applied directly (eg. it is a module)
    - overall purpose, or unifying focus of included components
    - an overview or example of the expected output
  - `<xd:param/>` describing all external stylesheet parameters
- Document all top-level stylesheet components, except:
  - stylesheet parameters
  - the default output declaration
  > Both of these should already be documented by the stylesheet-scope documentation block
- Include `<xd:param/>` documentation for all template and function parameters
- Include `<xd:return/>` documentation for all call-by-name templates and functions
- Provide brief descriptions of [complicated template match patterns](#user-content-complicated-pattern)

## Schematron
- Every `schema` must have a `title`
- Every `pattern` must have a `title`
- `assert` text should be a "positive statement of a constraint"
- `report` text should be a "positive statement of a found pattern or a negative statement of a constraint"
- Explain complicated XPath with XML comments

# Code style
> *Note:* only applies to code in Git
- Enforce code style in builds (failing if they are not met!)
- Limit line length to 80 characters
- Indent with 4 spaces

## Schemas
- Don't report warnings that can't be fixed
  > People quickly learn to ignore warnings if they can't make them go away
- Keep Schematron out of ODD

## XSLT
- Use version 3.0 whenever possible
- do not use packaging features (`xsl:package`, `xsl:use-package`, etc)
  > Packages aren't usable in Saxon-HE without writing Java code to load them

## XPath
- control formatting:
```
if (condition) then
   do
else
   if (condition) then
     do-othercode
   else
     another
```
- SHOULD have line breaks only:
  - before path steps (`/`)
  - before filters (`[..]`)
  - after `(` or before `)`
  - after `,` or `|`, or keywords
- use value comparators when comparing values (lt, le, gt, ge)
- count=0, not, exists, etc: document your choice and explain it
- never use implicit exists#1 in an if statement



## XSLT
- must be version 2.0
- must use .xsl extension
- templates with complicated @match values should be named. <a id="def-complicated-pattern"></a>"Complicated" means
  - predicate using a function
  - three or more path steps
  - has a "union" clause
  - has an "except" other than combined with "*"
- other templates MAY be named
- stylesheet should have a documentation block describing
- all top-level elements should have documentation (templates, variables, etc)
- key name: "_to_" eg "id_to_person"
- naming:
  - camelCased
  - named templates should use the namespace prefix of their module
  - matching
- xsl:apply-templates should use `mode="#current"` when possible
- all functions must be namespaced
  - any imported module must use its own
  - matching templates in a function module must use a mode using the module namespace prefix
- namespaced functions and named templates should not be mixed with non-namespaced templates in the same file
- one-off functions (never imported) may 
- must always have an xsl:output element
  - must use utf-8
- name files used as includes with "_module" postfix
- name files that should never be included with a "_master" postfix
- use xsl:import for function modules
- use xsl:include for factored out template modules
- everything should be typed (@as): templates, params, variables, etc
- shouldn't use mixed-type sequences - use XML fragments instead (in the right namespace!)
- xslt that is applied to itself should use "_self_master" postfix in filename (eg. "foo_self_master.xsl"), and mention this behaviour in the top-level documentation
  - and are always master files!
- short functions and templates are good
- prefer xsl elements over complicated XPath
- always use xsl text for non-whitespace in templates and functions
  - exception: attribute constructors
- never use attribute-value templates in a literal @xml:id attribute
- don't use ##*## without a namespace unless you really mean it!


# TEI encoding
- use Gregorian dates
  > We're deferring- use a standard documentation format for each kind of code file (see language specific sections)
 the problem for now, assuming that all the dates we have already encoded are in Gregorian. We are only concerned with marking up dates in our metadata, not in content.
