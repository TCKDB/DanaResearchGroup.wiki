Could someone write essential points from this talk?
https://open.spotify.com/episode/49dibRsd2n5g9mdcpOstXT

Also, include a nice guide of how to write an abstract

# An IDE for writing?
Drafting and formalizing research papers may be accomplished using similar tools and workflows to software development.
One of the very popular approaches is to write and typeset scientific documents and papers using [LaTeX](https://www.latex-project.org/), which allows you to write in plain text and specify formatting, inserted figures, etc. as kinds of markup and links, making it easy to build and update documents.

Supported for LaTeX may be integrated into many general-purpose IDEs (like [atom](https://atom.io/)), but it a dedicated editor can be easier to use and will contain many more features, e.g. Fuller's favorite [TeXstudio](https://www.texstudio.org/).

And just like with writing code, we need a TeX base distribution to which we can add packages that we can import (to reuse code written by others) and we have a choice of compilers to assemble our (PDF) documents from our source code.

Just ask to learn more about getting set-up.

# Inegrated bibliographies and citations
A really powerful and delightful feature of writing in LaTeX is bibliography creation.
With the program [BibTeX](http://www.bibtex.org), we can have files of citation information that we may reference in our main LaTeX documents with simple keys, e.g. `\cite{Fuller.2021}` which will then cause the appropriate entry in the BibTeX database to be added to the paper bibliography at compile time and with the correct foot- or endnotes.

Just like with writing in LaTeX, managing a BibTeX citation file may be done manually, but is most easily accomplished with a dedicated program.
To easily create, edit, and manage a bibliography file, Fuller's program of choice is [JabRef](https://www.jabref.org/), which can import full entries from [DOIs](https://www.doi.org/), which are now assigned to virtually all scholarly research.

To manage libraries of downloaded papers and their reference information, the [Zotero](https://www.zotero.org/) reference manager is a good and popular choice.
It is extensible with plugins, like [ZotFile](http://zotfile.com/), for renaming and linking downloaded articles to database entries.
Zotero and similar programs can also output BibTeX files, but these are not necessarily as easy to manipulate or customize as in JabRef.