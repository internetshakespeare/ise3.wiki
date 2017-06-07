dates
 - postpone decision for now.. use Gregorian
 - for ISE, assuming no dates marked up in content, all in metadata

# Subversion / Git etiquette
- everyone will use develop branch in internetshakespeare/ise3 repo
 - don't bother branching/forking for now
- use issues for code
- if Asana task comes up about code, turn it into github issues
- if tasks involve work for Janelle, use Asana

# File organisation
- canonical TEI should be kept in ise3 subversion repo
- once a text is moved into ise3, the IML is deprecated
- IML is staying in ise-developers repo, along with IML-TEI scripts

# Authentication / Passwords

# Source code

## All formats
- things should be documented, using a standardised format
- diagnostics should check documentation and stop the build if any documentation is missing
- 80 characters line limit

## XPath
- control formatting:
```
if (condition) then
   do
else
   if (condition) then
     do-other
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

## XML

### TEI
- 

### ODD
- keep schematron out of ODD
- default TEI schematron goes in RNG
- our own schematron goes in separate files

### XSLT
- must be version 2.0
- must use .xsl extension
- use oxygen documentation elements https://www.oxygenxml.com/doc/versions/19.0/ug-editor/topics/XSLT-Stylesheet-documentation-support.html
- templates with complicated @match values should be named. "Complicated" means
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

### Ant

### Schematron
- should be mostly self-documenting through asserts and reports
- should explain complicated XPath

# Enforcement
## in Oxygen project
- 4-space indent
## by Jenkins
- documentation coverage



style violations should be reported as errors, not warnings

# Languages we will use
- TEI
- XSLT
- Ant + Javascript
- Schematron
- Java strongly discouraged for now

# Software we will use
- Git
- Subversion
- Oxygen
- (eXist optional)
