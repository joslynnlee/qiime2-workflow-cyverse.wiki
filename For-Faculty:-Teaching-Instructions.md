### Scaling this computational approach in the classroom:

1. [Requesting an educational allocation from CyVerse](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/_new#requesting-an-educational-allocation-from-cyverse)
2. [Identifying Data Sets](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/_new#identifying-datasets)
3. [Computational requirements](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/_new#computational-requirements-for-atmosphere)
4. [Tips for teaching in the classroom](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/_new#tips-for-teaching-in-the-classroom)

***

### Requesting an educational allocation from CyVerse
 
You can reserve a portion of Atmosphere's cloud resources for classes or workshops. Have your students run identical analyses in identical environments. This is essential to let CyVerse know many individuals will be requesting compute power. For the microbiome analysis, running on an XLarge3 instance size requires planning. Contact the CyVerse Support Team at support@cyverse.org for more information for large scale classroom reservations. 

Under the CyVerse User Portal, the forms can be found under the tab `Forms`. Instructors must request the reservation through one of the following forms: 

1. Atmosphere: Supervisor Authorization for Student Access
![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-request-form/forms-top.png)

1. Teaching others about CyVerse requesting an educational allocation.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-request-form/forms-bottom.png)

For "Atmosphere: Supervisor Authorization for Student Access" form:

Students will need to register for a CyVerse account and give you their `.edu` email address and username for the authorization process. This is a support form to be filled out by the supervisor or professor sponsoring the graduate/undergraduate students who have requested access to Atmosphere. This is for research groups or individual students.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-request-form/supervisor-form.png)

For "Atmosphere: Reserving Cloud for Education" form: 

This is a form to request a reservation of Atmosphere cloud resources for a class or workshop. It has to be filled out by the supervisor or professor conducting the class or workshop. Students will need to register for a CyVerse account and give you their `.edu` email address and username for the registration process.

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-request-form/reserving-cloud-education.png)

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/_new#scaling-this-computational-approach-in-the-classroom)

### Identifying Datasets

Most educators have a dataset they need to analyze and lack the infrastructure to run the computationally intensive jobs. If educators do not have a dataset, choosing research journals and getting the raw reads from the [Sequence Read Archive (SRA)](https://www.ncbi.nlm.nih.gov/sra) is one place to start. The raw data must be set-up in a manner to get the `.sra` format into `.fastq.gz` or `.fastq` format. A repository of raw 16S rRNA data is [Qiita (canonically pronounced cheetah)](https://qiita.ucsd.edu/) is an open-source microbial study management platform. 

> Note: Keep in mind to provide authentic and real-world datasets learners can relate or connect. This will increase the learners' interest and show relevance in their lives.

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/_new#scaling-this-computational-approach-in-the-classroom)

### Computational requirements for Atmosphere

Atmosphere provides easy to use **web access** to cloud resources and is designed to accommodate computationally and data-intense bioinformatics tasks.  Within Atmosphere, you launch an instance (a launched image of a virtual machine), selecting from the list of available images (a template of a virtual machine containing an installed operating system, software, and configuration). Though not required, it is recommended that you familiarize yourself with Linux command-line, as some actions require some degree of knowledge of the command-line interface.

What browser should I use?
Atmosphere is developed for Chrome but should also work in Firefox and Safari.

Can I use my own data with Atmosphere?
Yes, you can upload your own data to the CyVerse Data Store and transfer to the VM you've launched.

How much does CyVerse cost?
Cyverse is funded by the National Science Foundation, it is free to use. Please cite or acknowledge CyVerse in any research that uses CyVerse resources or extends the cyberinfrastructure.

The suggested format to acknowledge CyVerse in a paper, a poster, or a presentation is:

* This material is based upon work supported by the National Science Foundation under Award Numbers DBI-0735191 and DBI-1265383. URL: www.cyverse.org

If you would like to cite a CyVerse publication, please cite one or both of these papers:

* Merchant, Nirav, et al., "The iPlant Collaborative: Cyberinfrastructure for Enabling Data to Discovery for the Life Sciences," PLOS Biology (2016), doi: 10.1371/journal.pbio.1002342.

* Goff, Stephen A., et al., "The iPlant Collaborative: Cyberinfrastructure for Plant Biology," Frontiers in Plant Science 2 (2011), doi: 10.3389/fpls.2011.00034. 

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/_new#scaling-this-computational-approach-in-the-classroom)

### Tips for teaching in the classroom

This section is designed to share teaching on the computer. Compiled from various resources like [The Carpentries Train the Trainers](https://carpentries.github.io/instructor-training/). The following topics are areas to consider when first starting in the area of computational biology and bioinformatics. 

[Creating a positive learning environment](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/_new#creating-a-positive-learning-environment)

[Refrain from](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/_new#refrain-from-words-directly-from-the-carpentries)

[Tools in the classroom](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/_new#tools-in-the-classroom)

#### Creating a Positive Learning Environment

Creating a positive learning environment is an important first step to setting the stage for learner success. A positive learning environment helps people concentrate on learning. As instructors, it is crucial to establish the workshop setting as a safe space for learning. Start class today by telling the students you’re proud of them and how hard they are working. Tell them you are enjoying working with them this quarter.

_Presenting the instructor as a learner._ 

Admitting that you don’t know everything is part of showing that it is acceptable to make mistakes, and encouraging a growth mindset in learners. Using participatory live coding, our chosen method for teaching concepts, is very useful for this reason. It is common to make errors while coding. When done well, these errors can be very instructive for novice learners.

_Encouraging learners to learn from each other._ 

Acknowledge that some of the material can be difficult and that they will learn more working together. Asking more advanced learners to help beginner learners is a good way to maximize learning for both.

_Show your own passion and enthusiasm for the discipline._  

No one likes to be made fun of, and talking badly about people who use GUIs, or who aren’t writing their thesis in LaTeX is unlikely to make them excited about learning your favorite scripting language.

To find more examples, see ([Lee's Create Inclusive Community](https://carpentries.github.io/instructor-training/files/papers/lee-create-inclusive-community-2015.pdf)). This highlights various ways to mitigate stereotype threat, imposter syndrome, recruitment and retention in computer science.

#### Refrain from (words directly from [The Carpentries](https://carpentries.github.io/instructor-training/)):

- Telling learners they are "bad/dumb/silly/etc" because they use Excel and/or Word, don’t modularize their code, etc.
- Saying negative things about Windows and praise Linux, e.g., say that the former is for amateurs.
- Criticize GUI applications (and by implication their users) and describe command-line tools as the One True Way.
- Pretend to know more than you do. People will actually trust you more if you are frank about the limitations of your knowledge, and will be more likely to ask questions and seek help.
- Use the J word (“just”) or other demotivating words we talked about in a previous lesson. These signal to the learner that the instructor thinks their problem is trivial and by extension that they therefore must be stupid for not being able to figure it out.
- Take over the learner’s keyboard. It is rarely a good idea to type anything for your learners. Doing so can be demotivating for the learner (as it implies you don’t think they can do it themselves or that you don’t want to wait for them). It also wastes a valuable opportunity for your learner to develop muscle memory and other skills that are essential for independent work.
- Feign surprise. Saying things like “I can’t believe you don’t know X” or “You’ve never heard of Y?” signals to the learner that they do not have some required pre-knowledge of the material you are teaching, that they don’t belong at the workshop, and it may prevent them from asking questions in the future.
- Inclusive language. With the use of arbitrary names in examples. Choose a broader
selection (Juan, Neha, Maria, Minseo, Mohammed, instead of just Jane Doe and John Smith). Avoid heteronormative examples (e.g., bijective function between sets “boys” and “girls”). Remove gendered pronouns, especially those used in ways that conform to stereotype. Use of “they” (along with their/them) is now widely accepted as a neutral alternative to arbitrarily choosing between “he” and “she,” or the awkward construction “he or she.” Never say, “This UI is so easy your mom could use it” or “How would you explain this to your mom?” or other phrases that equate women with lack of tech savvy.

(For more on this see the [Recurse Center’s Social Rules](https://www.recurse.com/manual#sec-environment))

#### Tools in the classroom

_Sticky notes_ 

Colored notes can be used in various ways. **Green vs Red** `Green` indicates "completed task" and `Red` indicates "I am stuck". After a few steps, remember to check in with the learner's progress. This helps in larger classrooms to see how many are stuck or provide clarity on a point that needs more information. 

Learners can take their own format:

![](https://github.com/joslynnlee/qiime2-workflow-cyverse/blob/master/images-teaching-tips/sticky-notes.png)

_Minute Cards_ 

Use sticky notes or index cards as minute cards to get anonymous feedback from learners. Learners write one positive thing on a sticky note, and one negative thing on another yellow one. Alternatively, asking for clarity on a certain topic for the next class session.

> Example “positive” prompts:
>
> What is the most important thing you learned today.
>
> What new skill are you most excited about using?
>
> Example “negative” prompts:
>
> Write down one thing that is confusing and you’d like clarification on.
>
> What is one specific question you have about the material?

_Check your font and resolution size_  

In the classroom, check the room and go to the further location. Test the size of the font of what is on your screen from that viewpoint. Check the terminal size and adjust when opening up the program. Learners may alert you when they cannot see but some may not.

_Check lighting_ 

A completely dark classroom can be difficult for learners to focus. Find the correct lighting that allows you to see faces and screens. Remind remind to put their sticky notes up for quick feedback.

_Demonstrate organizing computer screen_ 

New learners may not know how to fit multiple windows on their screen. Opening up your multiple browsers, terminal, text editor and folders to show the learners how you use the computer.

_Go slowly and say what you are doing as you type_ 

When teaching on the computer, learners are typing and looking up at the screen along with processing information being stated. Be clear when giving commands. To avoid learners of getting lost, remind them to look at the screen to focus and then give them the words to do the action. Working in Jupyter Notebooks allows insertions of stopping points written in text. This takes practice.

[Back to top](https://github.com/joslynnlee/qiime2-workflow-cyverse/wiki/_new#scaling-this-computational-approach-in-the-classroom)