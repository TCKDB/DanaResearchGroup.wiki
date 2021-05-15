## Installing Python

We use Python within a data science platform called **Anaconda**. Anaconda comes with a dependency manager called Conda, which assists in managing all external libraries and their versions that we will use within Python.

To install Anaconda, download it on you Linux machine from <a href="https://www.anaconda.com/products/individual">here</a> - scroll down and chose “64-Bit (x86) Installer” under “Linux”.

Then open your [terminal](https://github.com/TCKDB/DanaResearchGroup/wiki/tips#to-open-a-terminal-do-one-of-the-following), go to the folder you downloaded the Anaconda <code>.sh</code> file into (using the <code>cd</code> command), and type:

<code>bash Anaconda3-2021.05-Linux-x86_64.sh</code>

Your file may have a different name than what’s written in the above command (a more updated version). If you’re in the correct folder, you can simply type <code>bash An</code> and press <code>Tab</code> to auto-complete the correct file name.


If you are interested in learning Python, consider the following online resources: 

<a href="https://campus.gov.il/course/course-v1-cs-gov_cs_selfpy101/
">CAMPUS</a>- Python course in Hebrew. 

<a href="https://www.udemy.com/courses/search/?price=price-free&q=python+&sort=relevance&src=ukw
">UDEMY</a>- you can choose what course you want to learn, based on topics, level, language, ratings, video duration etc. NOTE: see price filter button, there are many free courses. 


## Coding Practices 
- Software Carpentry workshops can help introduce you to some basic coding practices: working with a Unix shell, using Git, and basic Python commands (https://software-carpentry.org/lessons/). There is also a nice overview by the MolSSI group on scripting for scientific computing (https://education.molssi.org/python_scripting_cms/aio/index.html).
- Familiarity with a standard command line editor such as Vim, Emacs, or Nano makes editing and working on remote clusters easier.
- Most of our code will be in Python. You should familiarize yourself with PEP 8 guidelines (https://realpython.com/python-pep8/) and use tools like Pylint, Sublime Text’s AutoPEP8, or PyCharm to enforce good style. It can also be helpful to use optional type hints (https://docs.python.org/3/library/typing.html) so that others can more easily understand your code. Google has a comprehensive style guide for Python code here: http://google.github.io/styleguide/pyguide.html
- While working in Jupyter notebooks / Jupyter Lab is a great way to analyze experiments and provide tutorials of code, rigorous testing and reproducible research is more easily conducted with a well-organized and documented codebase software repository. 
- Using private repositories to store and update continuous work is a great way to keep a project backed up.
- Best practices in software development can change, so we should all inform each other of useful resources, helpful packages, and tools.
