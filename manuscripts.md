Could someone write essential points from this talk?
https://open.spotify.com/episode/49dibRsd2n5g9mdcpOstXT

## How to not write bad: Practical tips for scientific writing - Molecular Podcasting with Darren Lipomi
<strong>What is a paper?</strong>
A paper is an organized description of hypotheses, data and conclusion. It is intended to instruct the reader and to ultimately change his or her behavior. ~George M. Whitesides 

<strong>Start with an outline:</strong>
First paragraph of the introduction. Start by writing everything in bullet points for yourself, before organizing it. Write your first draft as if no one will ever read it. 


<strong>Components of a paper:</strong>
A paper is a layered device for delivering information. 

<ul>
<li><strong>Our goal when writing a paper:</strong></li>
PERSUASION- getting inside the mind of your reader, you want to teach someone your results. Moreover, getting you paper accepted and receiving funding. 
<li><strong>Hypothesis:</strong></li>
Making an explicit statement of your hypothesis. Having your hypothesis written down is a lot easier to direct your experiments in service of your hypothesis.  
<li><strong>Abstract:</strong></li>
The abstract comes first but it's the last thing written because we don't know what's in the paper yet. State the problem in one sentence, summary and key results- key values, be specific. 

Write why someone should care about the results- in the 3rd person.

Write the abstract in the present tense- different from the rest of the paper which should be written in the past tense.

<li><strong>Introduction:</strong></li> 
Eye catching first sentence: What we did, why we did it. What's new? And who cares?

Make sure to answer to answer those questions as explicitly as possible. 

<li><strong>Background:</strong></li> 
Allows you to make friends with other people in the field. Naming coworkers- saying that because of their work there are new questions that have come up that we are trying to answer. What are the holes in the literature of the field and why is filling there holes important. 

<li><strong>Experimental designs:</strong></li> 
A justification of why you did what you did. If this part isn't mentioned explicitly then sometimes it's part of the background. 

 
<li><strong>Results and Discussion:</strong></li> 
What were the results of the experiment and fabrication procedures? How do your results compare to the results or prediction of others? 

 <li><strong>Conclusion:</strong></li> 
The conclusions are your opportunity to say what we learned from an "airplane perspective" and what are the next steps. What do we need to do in order to develop this scientific field? And how are our results extendable to other systems? What are the shortcomings and what remains to be done? 
</ul>

Also, include a nice guide of how to write an abstract




# Writing a paper

A good manuscript outline will contain the following elements:
- Abstract: sentence-level summary that concisely describes the narrative of the entire paper. You might find the annotated Nature summary paragraph example a useful place to start, although this is longer than most abstracts for chemistry or CS venues.
- Introduction: paragraph-level outline (i.e., list of paragraphs and what each will include). What is the 10-20 year problem being addressed? What is the more specific question this paper addresses? What has been done in the past? Why is this different/better? The final paragraph should always contain an enumerated list of this paper’s contributions. There should be 2-4 contributions contained in each paper. It’s okay for these to be thematically related; it’s hard to include more than one point per paper. Also include a sketch for the “Figure 1”, which is often a conceptual schematic.
- Results: list of the key figure and table elements, which collectively summarize the most important experiments. How will results be depicted? Think about this early on--there are few things less interesting than a long manuscript full of quantitative results tables.
- Discussion: any placeholder discussion sections of interesting analyses/conclusions that we already know can be included.
- SI: any placeholder SI sections that define the total set of experiments to be performed for the paper.




# An IDE for writing?
Drafting and formalizing research papers may be accomplished using similar tools and workflows to software development.
One of the very popular approaches is to write and typeset scientific documents and papers using [LaTeX](https://www.latex-project.org/), which allows you to write in plain text and specify formatting, inserted figures, etc. as kinds of markup and links, making it easy to build and update documents.

Supported for LaTeX may be integrated into many general-purpose IDEs (like [VS Codium](https://vscodium.com/) or [atom](https://atom.io/)), but a dedicated editor can be easier to use and will contain many more features, e.g. Fuller's favorites [TeXstudio](https://www.texstudio.org/) and [Kile](https://kile.sourceforge.io/).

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

# More than just papers
While LaTeX provides typesetting for articles and reports (or theses), it's extensible nature lends itself to producing slide presentations and posters for conferences, as well as a CV when applying for that next job.

Some group templates for posters and slide decks and under development on [github](https://github.com/mefuller/LaTeX_Presentations) and Fuller is one of the maintainers for the [moderncv](https://github.com/moderncv/moderncv) LaTeX class.