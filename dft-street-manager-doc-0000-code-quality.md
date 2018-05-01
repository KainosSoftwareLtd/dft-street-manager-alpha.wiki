# Code Quality

## Code Review 

### Process

### Checklist

## Coding Standards

### JavaScript Coding Standards

All JavaScript code must conform to the [Standard JS](https://github.com/standard/standard) style guide.

Any new JavaScript components developed should include a step to lint the source files as part of the package.json test script definition, before any unit tests are run:

E.g.

`"scripts": {`
  `"test": "node_modules/.bin/standard"`
`}`

Standard should also be enabled for your development IDE.

A list of plugins for all common editors can be found here: [Text Editor Plugins](https://github.com/standard/standard#are-there-text-editor-plugins)

**Conventions**

For conventions and other recommendations we will use the [AirBnB public standard](https://github.com/airbnb/javascript) where they do not conflict with StandardJS.

**Naming**

Routes should be named after the page they represent (e.g. )
Domain objects should be named after the data they represent (e.g. )
Data/Query objects should be named after the operation they perform (e.g. )

### Database Conventions

See [Data model and standards](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/dft-street-manager-spike-0004-data-model)

### API Design Principles

See [here](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/dft-street-manager-doc-0005-api-design-documentation)

## Github

See details of [feature branch workflow](https://github.com/KainosSoftwareLtd/dft-street-manager-alpha/wiki/dft-street-manager-doc-0002-solution-architecture) within Solution Architecture

### Use Atomic Commits

As a general rule we should strive to keep commits **atomic**.

That means any given commit should encapsulate a single feature, fix or improvement.

For example, don't mix bug fixes with features. Try to keep the scope of the commit to a single purpose. This will help greatly with code reviews, rollback of changes and maintaining sanity in the repository log.

### Effective Commit Messages

Good commit messages are an effective way to communicate _context_ about a change to other members of the development team.

Let's adopt the following conventions:

* The first line is the subject
* All other lines contain the body
* Separate subject from body with a blank line
* Try to keep the subject to 60 characters max (GitHub truncates subjects longers than 69 chars with ellipsis)
* The subject should be a proper sentence, so capitalise it
* Do not end the subject line with a period
* Use the body to explain what and why versus how
* Wrap the body text at 72 characters

Full background post to these guidelines here: [Git Commits](https://chris.beams.io/posts/git-commit/)

### Branch Naming Conventions

Features: feature/sw-{story id}/short-description

E.g. `feature/sw-118/see-works-overdue-reinstatement`

Chores: chore/short-description

E.g. `chore/fix-docker-compose-public`